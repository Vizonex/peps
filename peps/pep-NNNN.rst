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

Future objects are based on the existing ``_asyncio.Future``.
The internal ``future_schedule_callbacks`` mechanism is intentionally
omitted; an optional ``PyLoop_CallSoon`` hook is provided instead so that
third-party event loops can supply a faster scheduling path.

.. c:type:: PyFutureObject

   C structure that exposes ``asyncio.Future`` to C. It supports adding
   callbacks, setting results and exceptions, and can be subclassed by
   third-party event-loop implementations.

.. c:var:: PyTypeObject PyFuture_Type

   The type object for :c:type:`PyFutureObject`.

.. c:function:: PyObject *PyFuture_New(PyObject *loop, PyLoop_CallSoon *call_soon)

   Creates a new :c:type:`PyFutureObject`. If *loop* is ``NULL``, the
   current event loop is obtained via the same mechanism used by
   ``asyncio.get_event_loop()``. Returns a new reference on success or
   ``NULL`` on failure. The optional *call_soon* hook may also be set
   later with :c:func:`PyFuture_SetCallSoon`.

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

Task objects share most of the Future C API. Operations that are
invalid for tasks (``set_result`` / ``set_exception``) are deliberately
omitted.

.. c:function:: PyObject *PyTask_New(PyObject *coro, PyLoop_CallSoon *call_soon,
                                     PyObject *loop, PyObject *name,
                                     PyObject *context, int eager_start)

   Creates a new :c:type:`PyTaskObject` that will run the given coroutine
   *coro* on *loop*.

   - *coro* must be a coroutine object (native or non-native).
   - *loop* may be ``NULL``; in that case the current event loop is used.
   - *call_soon* is an optional performance hook (may be ``NULL``).
   - *eager_start* may be ``0`` when eager starting is not required.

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


Notes on Subclassing
~~~~~~~~~~~~~~~~~~~~

Subclassing of :c:type:`PyFutureObject` and :c:type:`PyTaskObject` is
supported. A custom ``PyLoop_CallSoon`` hook may be installed inside a
subclass's ``tp_init`` via :c:func:`PyFuture_SetCallSoon` or
:c:func:`PyTask_SetCallSoon`. This preserves the benefits of subclassing
while still allowing optimal low-level performance.

Rejected Ideas
==============

Custom stepper mechanism
------------------------

A fully custom stop/resume stepper was considered but ultimately rejected
in favour of subclassing :c:type:`PyFutureObject` / :c:type:`PyTaskObject`.
A proof-of-concept custom Task that reduces higher-level
``loop.call_soon`` calls can be found in the
`winloop pull request <https://github.com/Vizonex/Winloop/pull/170>`__.


Backwards Compatibility
=======================

A PyPI package will provide backwards-compatible C modules for CPython
3.11–3.15 (both GIL-enabled and free-threaded builds). The package will
ship modified versions of the ``_asyncio`` module that expose the capsule
and the ``asyncio.h`` header. This allows low-level event-loop libraries
to experiment with the new API before it lands in a future CPython
release.

- :c:type:`PyFutureObject` and :c:type:`PyTaskObject` will be subclassable
  from the existing ``_asyncio`` types, with an additional
  ``PyLoop_CallSoon`` field.
- :c:func:`PyTask_New` will treat *eager_start* as unsupported on 3.11
  and raise an error if a non-zero value is passed.


Security Implications
=====================

This PEP has no known security implications.

How to Teach This
=================

The new APIs will be documented in the C API reference. A tutorial
showing how to create custom Tasks and work with low-level Futures will
be added to the documentation.

Acknowledgements
================

Thanks to Fantix (uvloop maintainer) for the original private discussion
and to Andrew Svetlov for inspiration drawn from aiohttp.

Copyright
=========

This document is placed in the public domain or under the
CC0-1.0-Universal license, whichever is more permissive.
