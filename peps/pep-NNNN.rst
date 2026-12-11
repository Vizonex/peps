PEP:
Title: Public C-API for Asyncio Module Functions and Related Objects
Author: Vizonex <VizonexBusiness@gmail.com>
Status: Draft
Type: Standards Track
Created: 08-Dec-2026
Python-Version: 3.16


Abstract
========

This PEP proposes enhancements to the ``Asyncio`` ecosystem
which includes a C-API Capsule from the underlying ``_asyncio``
module which functions provided to enhance performances related
to ``Task`` and ``Future`` objects and other apis belonging to the
``_asyncio`` module.

In particular it is proposed that ``Future`` and ``Task`` objects
should be provided with a C-API along with functions to improve
the capabilities and performances related to eventloops. This
proposal is unrelated to :pep:`852` which handles coroutines,
This propsoal seeks to enhance the performance of asyncio code in
other ways by establishing a stronger compatibility layer for
low level asyncio code.

Motivation
==========

Existing Third Party projects have been made for enhancing
asyncio's performance using lower level languages such as
``Zig`` and ``Cython`` and Rust via ``PyO3`` and possibly ``CPython`` itself
each of them have no strong compatibility layers for
asyncio ``Task`` and ``Future`` objects.

- `aiofastnet <https://github.com/aio-libs/aiofastnet>`__
- `blazio <https://github.com/lalinsky/blazio>`__
- `compio-py <https://github.com/compio-rs/compio-py>`__
- `leviathan <https://github.com/kython28/leviathan>`__
- `rloop <https://github.com/gi0baro/rloop>`__
- `rsloop <https://github.com/RustedBytes/rsloop>`__
- `talyn <https://github.com/cwt/talyn>`__
- `uringcore <https://github.com/ankitkpandey1/uringcore>`__
- `uvloop <https://github.com/MagicStack/uvloop>`__
- `winloop <https://github.com/Vizonex/winloop>`__
- `zuvloop <https://github.com/Kludex/zuvloop>`__


Rewriting Task Objects and Future Objects is a bad approach
-----------------------------------------------------------

A maintainer has attempted speed up an eventloop down to even
resorting to rewrite the ``Future`` or try and statically cast
them using ``Cython`` or with header file written in C with a
full on copy of the ``_asynciomodule.c`` module for versions
between 3.9-3.16 which can be seen as dangerous and bad for
multiple reasons.

    - Writing the Future object in Cython
        A Pull Request Made for attempting to speed up `winloop <https://github.com/Vizonex/Winloop/pull/164>`__ using a Cython.
        While this is useful it comes at the cost of not being able to ran at it's highest possible
        performance as it is treated as a Pure Python Future
        rather than one written in CPython itself.

    - Static Casting
        Another Pull Request trying to statically cast objects
        using multiple versions of python to try and
        speed up Cython's ability to detect ``Task`` and
        ``Future`` types in `winloop <https://github.com/Vizonex/Winloop/pull/192/changes>`__
        but with the downside of costlier calls and performance
        because no C-API calls exist for them yet.


    - Subclassing Future Objects to make Tasks.
        Attempting to subclassing Task objects with custom
        stepping mechanisms as outlined by this
        `pull request <https://github.com/Vizonex/Winloop/pull/170>`__
        which attempts to use a different less costly approach
        than calling ``loop.call_soon`` every time.


This lack of an official compatibility layer is is not
just unique to ``Cython`` itself but is a also
an issue with seen ``CPython`` and ``PyO3``.


Specification
=============

The Following Objects, Functions and Asyncio Exceptions should
be made pubically available through an ``asyncio.h`` file
which should be located in the same location as ``datetime.h``
in later updates of python. It shall be attached under the
``PyAsyncioAPI`` capsule name. Ease of access to said Capsule
can be established off the already existing C ``_asyncio`` module.



Asyncio Functions and Extensions
--------------------------------

Other asyncio c-api functions shall include the following functions
these functions to allow :c:type:`PyFutureObject` and :c:type:`PyTaskObject`
types to be safely subclassed.

.. c::macro:: PyAsyncio_IMPORT

    Macro will work the same as outlined by :c:macro:`PyDateTime_IMPORT`
    which must be invoked before using any part of the outlined Asyncio C-API.


.. c:type:: int (*PyLoop_CallSoon)(PyObject* loop, PyObject* func, PyObject* arg, PyObject* context);

    A hookable callback that can be optionally to applied to the :c:type:`PyFutureObject` or
    :c:type:`PyTaskObject`. These can provide a speedup the underlying eventloop if the user
    has a custom eventloop to provide. Users should return ``-1`` on exception and ``0`` on
    success.


.. c:function:: int PyAsyncio_RegisterTask(PyObject* task)

    Register a new task in asyncio to existing executed loop.
    Returns ``0`` on success and ``-1`` on failure.


.. c:function:: int PyAsyncio_UnregisterTask(PyObject* task)

    Unregisters a task in asyncio from the executed loop.
    Returns ``0`` on success and ``-1`` on failure.


.. c:function:: int PyAsyncio_RegisterEagerTask(PyObject* task)

    Register a new eagar task in asyncio as executed by loop.
    Returns ``0`` on success and ``-1`` on failure.


.. c:function:: int PyAsyncio_UnregisterEagerTask(PyObject* task)

    Unregisters an eagar task in asyncio from the executed loop.
    Returns ``0`` on success and ``-1`` on failure.


.. c:function:: int PyAsyncio_EnterTask(PyObject* task)

    Proxy of ``_asyncio._enter_task`` allowing users to subclass.
    Returns ``0`` on success and ``-1`` on failure.


.. c:function:: int PyAsyncio_LeaveTask(PyObject* task)

    Proxy of ``_asyncio._leave_task`` allowing users to subclass
    Returns ``0`` on success and ``-1`` on failure.


.. c:function:: PyObject* PyAsyncio_CurrentTask(PyObject* loop)

    Return a currently executed task from the provided eventloop
    this can also be a custom task, C Task or a pure python task.
    Returns ``NULL`` on failure.


.. c:function:: int PyAsyncio_IsCoroutine(PyObject* coro)

    Proxy of ``_asyncio.is_coroutine`` checks if an object is
    a native or non-native coroutine.

.. c:function:: PyObject* PyAsyncio_AllTasks(PyObject* loop)

    Proxy of ``_asyncio.all_tasks`` Returns a set of all tasks for
    the loop.

.. c:function:: int PyAsyncio_IsFuture(PyObject* obj)

    Checks if a python object is a custom, subclassed or direct
    :c:type:`PyFutureObject`.




Asyncio Exceptions
------------------
Exceptions shall be attached to the ``PyAsyncioAPI`` like
all the other items listed.

.. c:var:: PyObject* PyExc_CancelledError

    Equivalent of ``asyncio.CancelledError``

.. c:var:: PyObject* PyExc_InvalidStateError

    Equivalent of ``asyncio.InvalidStateError``



Asyncio Future Type Objects
---------------------------
Future objects shall be established from the existing ``asyncio.Future``
object. ``future_schedule_callbacks`` is not here because a different approach
as an optional hook can be established for speeding up third-party eventloop
implementations.


.. c:type:: PyFutureObject

    A CPython Structure that exposes C :class:`asyncio.Future`
    to C, it can append callbacks, set results as well as
    exceptions. It can be subclassed for different third
    party event loop needs to enable different performance
    enhancements and behaviors.


.. c:var:: PyTypeObject PyFuture_Type

    The type object for :c:type:`PyFutureObject` types.

.. c:function:: PyObject* PyFuture_New(PyObject* loop, PyLoop_CallSoon* call_soon)

    Creates a new :c:type:`PyFutureObject` object. Loop attribute
    can optionally be set to ``NULL`` which shall invoke the
    ``_asyncio.get_event_loop`` function. It returns ``NULL``
    if an exception was raised during the creation of the object.
    A call_soon attribute can be added either here or with
    :c:func:`PyFuture_SetCallSoon`.


.. c:function:: int PyFuture_SetCallSoon(PyObject* fut, PyLoop_CallSoon* call_soon)

    Sets a new scheduling path for the provided :c:type:`PyFutureObject`.
    It returns ``-1`` on error and ``0`` on success.

.. c:function:: int PyFuture_GetResult(PyObject* fut, PyObject** result)

    Gets the result of the underlying :c:type:`PyFutureObject` type.
    returns ``0`` on success with underlying future result set.
    Otherwise it returns ``-1`` with the existing exception raised otherwise :exc:`TypeError`
    is raised if the type is not a :c:type:`PyFutureObject` or subclass of
    it with the result set to ``NULL``.

.. c:function:: int PyFuture_GetException(PyObject* fut, PyObject** exception)

    Gets the exception of the underlying :c:type:`PyFutureObject` type.
    returns ``1`` if exception was set instead of a result. ``-1``
    if the type is not a :c:type:`PyFutureObject` or subclass of it
    with the exception set to ``NULL``.


.. c:function:: int PyFuture_SetResult(PyObject* fut, PyObject* result)

    Sets the Result of the underlying :c:type:`PyFutureObject` type.
    returns ``0`` on success and ``-1`` on error with :exc:`asyncio.InvalidStateError`
    raised or :exc:`TypeError` if the type is not a :c:type:`PyFutureObject` or subclass
    of it with the result set to ``NULL``.

.. c:function:: int PyFuture_SetException(PyObject* fut, PyObject* exception)

    Sets the exception of the underlying :c:type:`PyFutureObject` type.
    returns ``0`` on success and ``-1`` on error with :exc:`asyncio.InvalidStateError`
    raised if :c:type:`PyFutureObject` has already finished or was cancelled.

.. c:function:: int PyFuture_Cancel(PyObject* fut, PyObject* msg)

    cancels the underlying :c:type:`PyFutureObject` type with an optional message, if there is
    no message to provide the msg can be set to ``NULL``.
    returns ``0`` on success and ``-1`` on error with :exc:`asyncio.InvalidStateError`
    raised if :c:type:`PyFutureObject` has already finished or was cancelled previously.


.. c:function:: int PyFuture_AddDoneCallback(PyObject* fut, PyObject* callback, PyObject* context)

    adds a callback to the underlying :c:type:`PyFutureObject` type otherwise if finished
    it calls the object with the existing contextvar unless null.
    returns ``0`` on success and ``-1`` on error with :exc:`asyncio.InvalidStateError`
    raised if :c:type:`PyFutureObject` has already finished or was cancelled previously.
    Likewise it can be used with :c:type:`PyTaskObject` types also.


.. c:function:: int PyFuture_RemoveDoneCallback(PyObject* fut, PyObject* callback)

    Remove all instances of a callback from the "call when done" list.
    returns ``0`` on success and ``-1`` on error with :exc:`asyncio.InvalidStateError`
    raised if :c:type:`PyFutureObject` has already finished or was cancelled previously.
    Likewise it can be used with :c:type:`PyTaskObject` types also.


.. c:function:: int PyFuture_Done(PyObject* fut)

    Return ``1`` if the Future is done, ``0`` if not, ``-1`` on error with
    :exc:`TypeError` raised if the type is not a :c:type:`PyFutureObject` or
    subclass of it. Likewise it can be used with :c:type:`PyTaskObject` types also.


.. c:function:: int PyFuture_Cancelled(PyObject* fut)

    Return ``1`` if Future was cancelled, ``0`` if not ``-1`` on error with
    :exc:`TypeError` raised if the type is not a :c:type:`PyFutureObject` or
    subclass of it. Likewise it can be used with :c:type:`PyTaskObject` types also.


.. c:function:: PyObject* PyFuture_GetLoop(PyObject* fut)

    Return the event loop the Future is bound to. Returns ``NULL`` if
    Future object was not initialized with :exc:`RuntimeError` raised.
    Likewise it can be used with :c:type:`PyTaskObject` types also.

.. c:function:: int PyFuture_Check(PyObject* fut)

    Checks if an object is a class or subclass of :c:type:`PyFutureObject`.
    Users should use :c:func:`PyAsyncio_IsFuture` if a wider
    variety of ``Future`` & ``Task`` types can be checked.

.. c:function:: int PyFuture_CheckExact(PyObject* fut)

    Checks if an object is a exactly a class of :c:type:`PyFutureObject`.
    Users should use :c:func:`PyAsyncio_IsFuture` if a wider
    variety of ``Future`` & ``Task`` types can be checked.



Asyncio Task Type Objects
-------------------------

Task objects share the majority of the ``Future`` Object C API but shall
deliberately restrict certain operations such as ``set_result`` / ``set_exception``
which are not included as they are not meant to be implemented.

.. c:type:: PyTaskObject

    A CPython Structure that exposes C :class:`asyncio.Task`
    to C, it can append callbacks, set results as well as
    exceptions. It can be subclassed for different third
    party event loop needs to enable different performance
    enhancements and behaviors.


.. c:var:: PyTypeObject PyTask_Type

    The type object for :c:type:`PyTaskObject` types.


.. c:function:: PyObject* PyTask_New(PyObject* coro, PyLoop_CallSoon* call_soon, PyObject* loop, PyObject* name, PyObject* context, int eagar_start)

    Create a new :c:type:`PyTaskObject` that will run the given coroutine
    *coro* on *loop*.

    * *coro* must be a coroutine object (native or non-native).
    * *loop* may be ``NULL``, in which case the current event loop is
      obtained via the same mechanism used by
      :func:`asyncio.get_event_loop`.
    * *call_soon* is an optional hook (may be ``NULL``).
      When provided they replace the default scheduling paths for
      improved performance in alternative event-loop implementations.
    * *eagar_start* may be set to ``0`` if eagar starting is not needed

    Returns a new reference on success, or ``NULL`` on failure with an
    exception set.

.. c:function:: int PyTask_SetCallSoon(PyObject* task, PyLoop_CallSoon* call_soon)

    Sets a new scheduling path for the provided :c:type:`PyTaskObject`.
    It returns ``-1`` on error and ``0`` on success. For a lower-level option use


.. c:function:: int PyTask_Cancel(PyObject* task, PyObject* msg)

    cancels the underlying :c:type:`PyTaskObject` type with an optional message,
    if there is no message to provide the msg can be set to ``NULL``.
    returns ``0`` on success and ``-1`` on error with :exc:`asyncio.InvalidStateError`
    raised if :c:type:`PyTaskObject` has already finished or was cancelled previously.


.. c:function:: int PyTask_Step(PyObject* task, PyObject* exc)

    Advances a coroutine and and uses the default wakeup
    system to move to the next frame. return ``-1`` on failure
    and ``0`` on success.


.. c:function:: int PyTask_Uncancel(PyObject* task)

    Uncancels the underlying :c:type:`PyTaskObject` type.
    it shall return with the current number of cancels requests.
    returns ``-1`` if the function or type check fails.


.. c:function:: PyObject* PyTask_GetCoroutine(PyObject* task)

    Wrapper of ``_asyncio.Task.get_coro`` that obtains the
    underlying coroutine set with this task. Returns ``NULL``
    if there was no coroutine.


.. c:function:: PyObject* PyTask_GetContext(PyObject* task)

    Wrapper of ``_asyncio.Task.get_context`` that obtains
    the default or set underlying ``contextvars.Context``.
    Returns ``NULL`` when there is no Context set.


.. c:function:: PyObject* PyTask_GetName(PyObject* task)

    Wrapper of ``_asyncio.Task.get_name``.
    Obtains the name of the given Task in as :py:class:`str` object.


.. c:function:: int PyTask_SetName(PyObject* task, PyObject* name)

    Wrapper around ``_asyncio.Task.set_name``.
    It shall return ``-1`` if type check fails and ``0`` on success.


.. c:function:: int PyTask_Check(PyObject* fut)

    Checks if an object is a class or subclass of :c:type:`PyTaskObject`.
    Users should use :c:func:`PyAsyncio_IsFuture` if a wider
    variety of ``Future`` & ``Task`` types can be checked.


.. c:function:: int PyTask_CheckExact(PyObject* fut)

    Checks if an object is a direct class of :c:type:`PyTaskObject`.
    Users should use :c:func:`PyAsyncio_IsFuture` if a wider
    variety of ``Future`` & ``Task`` types can be checked.


Notes on Task vs Future API
~~~~~~~~~~~~~~~~~~~~~~~~~~~

* ``PyFuture_SetResult`` and ``PyFuture_SetException`` are **not**
  exposed for tasks. Attempting to call them on a task object raises
  :exc:`TypeError`.  Tasks obtain their result exclusively through
  coroutine completion or cancellation.

* All other Future functions that make sense for tasks
  (``PyFuture_AddDoneCallback``, ``PyFuture_RemoveDoneCallback``,
  ``PyFuture_GetLoop``, ``PyFuture_GetResult``, ``PyFuture_GetException``) may be used
  with :c:type:`PyTaskObject` instances.

* The registration helpers
  :c:func:`PyAsyncio_RegisterTask` /
  :c:func:`PyAsyncio_UnregisterTask` and the eager-task variants
  can use custom Tasks and Future objects so that, custom Task objects subclassed
  directly from :c:type:`PyFutureObject`, ``loop.create_task``,
  introspection tools and ``asyncio.all_tasks`` continue to work.


Notes on Subclassing Task and Future API
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Subclassing should be allowed whith :c:type:`PyFutureObject`
and :c:type:`PyTaskObject` types, adding ``PyLoop_CallSoon``
**should be allowed** using :c:func:`PyFuture_SetCallSoon`
or :c:func:`PyTask_SetCallSoon` inside of a ``tp_init`` function,
this helps prevent defeating the purpose of subclassing
the ``Future`` and ``Task`` objects at lower-levels while providing
safety to the user as well as still providing optimal performance
benefits.


Rejected Ideas
==============

Custom Stepper Mechanism Setup
------------------------------
While adding custom steppers for stop and resume callbacks would be
a nice addition it wasn't necessarily figured out. Subclassing
:c:type:`PyFutureObject` on the other hand works better in theory.
A proof of concept of what that may imply can be seen here where a custom
`Task Object for winloop <https://github.com/Vizonex/Winloop/pull/170>`__ .
It is a custom task that eliminates multiple higher level ``loop.call_soon``
callbacks with. Therefore changes to the rules for how, :c:func:`PyAsyncio_RegisterTask`
and friends work as well as type restraints are all left untouched.




Backwards Compatibility
=======================

Backwards compatible C Modules of asyncio with older CPython releases (3.11-3.15)
will provide Backwards compatibility as well as for GIL-enabled and GIL-disabled
builds via under a pypi package name which should contain modified versions of the
C ``asyncio`` with C-API Capsules described and ``asyncio.h`` packaged with it.
This will allow for different low-level eventloop libraries start experimenting
and distribute custom eventloops with the upcoming features.

    - :c:type:`PyFutureObject` and :c:type:`PyTaskObject` are subclassed directly off
        ``_asyncio.Task`` and ``_asyncio.Future`` with :c:type:`PyLoop_CallSoon` fields
        added to the structure.

    - :c:func:`PyTask_New` should conform to 3.11 by keeping *eagar_start* attribute at 0
      otherwise it should raise an error as the *eagar_start* attribute doesn't exist
      with that version.



Security Implications
=====================

This PEP has no known security concerns.


How to Teach This
=================

The new APIs will be outlined in the C API documentation.
A tutorial on making custom tasks and handling lower level
asyncio Futures will be made publicly available in the documentation.


Acknowledgements
================

1. Want to thank Fantix a uvloop maintainer and author
for the original private discussion as well as

2. `Andrew Svetlov  <https://stackoverflow.com/a/49813099>`__
one the authors and maintainers of aiohttp for the inspiration
behind this propsoal.

Copyright
=========

This document is placed in the public domain or under the
CC0-1.0-Universal license, whichever is more permissive.
