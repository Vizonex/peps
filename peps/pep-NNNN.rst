PEP: 
Title: Public C-API for Asyncio Module Functions at Related Objects
Author: Vizonex <VizonexBusiness@gmail.com>
Status: Draft
Type: Standards Track
Created: 08-Dec-2026
Python-Version: 3.16
Post-History: `Apr-13-2018 <https://stackoverflow.com/a/49813099>`__,


Abstract
========

This PEP proposes enhancements to the ``Asyncio`` ecosystem
which includes a C-API Caspule from the underlying ``_asyncio``
module which functions provided to enchance performances related 
to ``Task`` and ``Future`` objects and other apis belonging to the 
``_asyncio`` module.

In particular it is proposed that ``Future`` and ``Task`` objects
should be provided with a C-API along with funcitons to improve 
the capabilities and performances realted to eventloops. This 
proposal is unrelated to :pep:`852` but seeks to enchance the 
performace of asyncio code in other ways by establishing a strong
compatibility layer for low level asyncio code.

Motivation
==========

Existing Third Party projects have been made for enhancing
asyncio's performance using lower level langauges such as 
``Zig`` and ``Cython`` and Rust via ``PyO3`` and possibly ``CPython`` itself
each of them have no strong compatibility 
layers for making ``Future`` or ``Task`` and more easily 
accessible in lower level langauges. 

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


Rewriting Task Objects and Future Objects is a bad approch
----------------------------------------------------------

A maintainer has attempted speed up an eventloop down to even 
resorting to rewrite the ``Future`` or try and statically cast 
them using ``Cython`` or with header file written in C with a 
full on copy of the ``_asynciomodule.c`` module for versions 
between 3.9-3.16 which can be seen as dangerous and bad for 
multiple reasons.

- A Pull Request Made for attempting to speed up 
    `winloop<https://github.com/Vizonex/Winloop/pull/164>`__
    using a Cython. While this is useful it comes at the 
    cost of not being able to ran at it's highest possible
    performace as it is treated as a Pure Python Future 
    rather than one written in CPython itself.

- Another Pull Request trying to statically cast objects
    using multiple versions of python to try and
    speed up Cython's ability to detect ``Task`` and
    ``Future`` types in `winloop<https://github.com/Vizonex/Winloop/pull/192/changes>`__
    but with the downside of costlier calls and performance
    because no C-API calls exist for them yet.

- Subclassing is a useful approch but still lacks
    performance due to needing to still invoke upon
    python calls rather than ones written out in C.

- Attemping to subclassing Task objects with custom 
    stepping mechanisms as outlined by this 
    `pull request <https://github.com/Vizonex/Winloop/pull/170>`__
    which attempts to use a different less costly approch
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
``PyAsyncioAPI`` capsule name. Ease of access to said Caspule 
can be established off the already existing C ``_asyncio`` module.



Asyncio Functions and Extensions
--------------------------------

Other asyncio c-api functions shall include the following functons
these functions to allow :c:type:`PyFutureObject` and :c:type:`PyTaskObject`
types to be safely subclassed.

.. c::macro:: PyAsyncio_IMPORT

    Macro will work the same as outlined by :c:macro:`PyDateTime_IMPORT`
    which must be invoked before using any part of the outlined Asyncio C-API.


.. c:type:: int (*PyLoop_CallSoon)(PyObject* loop, PyObject* func, PyObject* arg, PyObject* context);

    A hookable callback that can be optionally to applied to the :c:type:`PyFutureObject` or 
    :c:type: `PyTaskObject`. These can provide a speedup the underlying eventloop if the user
    has a custom eventloop to provide. Users should return ``-1`` on exception and ``0`` on 
    success, This should not affect the behavior of the lower level `PyTask_Send` function
    which is offers custom callback functionality for stopping and resuming task execution.


.. c:type:: int (*PyTask_Wake)(PyObject* task, PyObject* arg)
    
    A Callback that can be wrapped to the lower level 
    :c:function:`PyTask_Send` it shall be used to request 
    that the user should invoke custom scheduling of 
    :c:function:`PyTask_Send` again. Users should Return ``0`` 
    when awaking the task was successful and ``-1`` if the 
    wake callback fails. 


.. c:function:: int PyAsyncio_RegisterTask(PyObject* task)
    Register a new task in asyncio to existing executed loop. 
    Returns ``0`` on success and ``-1`` on failure.


.. c:function:: int PyAsyncio_UnregisterTask(PyObject* task)
    Unregisters a task in asyncio from the executed loop.
    Returns ``0`` on success and ``-1`` on failure


.. c:function:: int PyAsyncio_RegisterEagerTask(PyObject* task)
    Register a new eagar task in asyncio as executed by loop. 
    Returns ``0`` on success and ``-1`` on failure.


.. c:function:: int PyAsyncio_UnregisterEagerTask(PyObject* task)
    Unregisters an eagar task in asyncio from the executed loop.
    Returns ``0`` on success and ``-1`` on failure


.. c:function:: int PyAsyncio_EnterTask(PyObject* task)
    Proxy of ``_asyncio._enter_task`` allowing users to subclass
    functionality from ``_asyncio.Task``.
    Returns ``0`` on success and ``-1`` on failure


.. c:function:: int PyAsyncio_LeaveTask(PyObject* task)
    Proxy of ``_asyncio._leave_task`` allowing users to subclass
    functionality from ``_asyncio.Task``.
    Returns ``0`` on success and ``-1`` on failure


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
Future objects shall be established from the existing ``_asyncio.Future``
object. ``future_schedule_callbacks`` is not here because a different approch
as an optional hook can be established for speeding up third-party eventloop 
implementations.


.. c:type:: PyFutureObject

    A CPython Structure that exposes :class:`_asyncio.Future`
    to C, it can append callbacks, set results as well as 
    exceptions. It can be subclassed for different third 
    party event loop needs to enable different performance
    enhancements and behaviors.

.. c:var:: PyTypeObject PyFuture_Type

    The type object for :c:type:`PyFutureObject` types.


.. c:function:: PyObject* PyFuture_New(PyObject* loop, PyLoop_CallSoon* call_soon)

    Creates a new :c:type:`PyFutureObject` object. Loop attribute
    can optionally be set to ``NULL`` which shall invoke the 
    ``_asyncio.get_event_loop`` funciton. It returns ``NULL``
    if an exception was raised during the creation of the object.
    A :c:type:`PyLoop_CallSoon` type can also be optionally added for the sake of
    additional performance which can replace the internal ``call_soon`` function
    in ``_asynciomodule.c``.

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
    Users should use :c:funciton:`PyAsyncio_IsFuture` if a wider 
    variety of ``Future`` & ``Task`` types can be checked.

.. c:function:: int PyFuture_CheckExact(PyObject* fut)

    Checks if an object is a excactly a class of :c:type:`PyFutureObject`.
    Users should use :c:funciton:`PyAsyncio_IsFuture` if a wider 
    variety of ``Future`` & ``Task`` types can be checked.



Asyncio Task Type Objects
-------------------------

Task objects have a simillar api :c:type:`PyFutureObject` but it respects
differnt things not being implemented like ``Task.set_result``, ``Task.set_exception``
which simply throw :c:type:`RuntimeError`. If users need to subclass 
off :c:type:`PyTaskObject` users must use the approperate ``PyTask_Send`` to 
move corutines rather than using :c:funciton:`PyFuture_SetResult` or :c:funciton:`PyFuture_SetException`
directly. :c:function:`PyFuture_GetResult` & :c:function:`PyFuture_GetException` on the otherhand
should be used for obtaining task results and exceptions. 


If Task Stepping needs lower level replicating or when a ``loop.call_soon`` function
is considered costlier then an api for it should be provided. 
An example of this might be using a different system to move corutines 
such as this `pull request <https://github.com/Vizonex/Winloop/pull/170>`__
which outlines an example of using a differnt system instead of needing to
create or make an asyncio handle for every ``Task._step`` that is called.


.. c:enum:: PY_TASK_SEND_EVENT
    Defines lower level events returning from 
    :c:function::`PyTask_Send`.

    .. c:enumerator:: PY_TASK_SEND_AGAIN
        
        Defines that the eventloop should call this
        task again when possible and that it has not 
        encountered any asyncio blocking awaitable
        Example: ``asyncio.Future`` or has been
        finished yet.
  
    .. c:enumerator:: PY_TASK_SEND_SLEEP

        Defines that the eventloop must pause
        execution of the task as an awaitable
        object (that is blocking) needs to finish
        first and that the attachable callback
        :c:type:`PyTask_Wake` should awaken 
        execution again.

    .. c:enumerator:: PY_TASK_SEND_COMPLETE

        Defines that the task has been either

        - completed with a result set
        - has an exception set
        - cancelled

        and that the task's underlying coroutine 
        should not be moved any futher.

    .. c:enumerator:: PY_TASK_SEND_ERROR

        Defines that an error has occured 
        when attempting to move the corutine.


.. c:type:: PyTaskObject

    A CPython Structure that exposes :class:`_asyncio.Task`
    to C, it can append callbacks, move coroutines with or 
    without custom stepping mechanisms and more.
 
.. c:var:: PyTypeObject PyTask_Type

    The type object for :c:type:`PyTaskObject` types.


.. c:function:: PyObject* PyTask_New(PyObject* coro, PyLoop_CallSoon* call_soon, PyObject* loop, PyObject* name, PyObject* context, int eagar_start)

    Creates a new :c:type:`PyTaskObject`. This function can be safely
    backported for 3.11 by simply keeping ``eagar_start`` to ``0``. 
    call_soon like with :c:funciton:`PyFuture_New` works the same way.
    name can be optionally set to ``NULL`` if no name attachemnt is provided.
    context can be optionally set to ``NULL`` or ``Py_None`` which will invoke 
    :c:funciton:`PyContext_CopyCurrent`. A loop paramenter likewise can also be 
    optionally provided or set as ``NULL``. 
    ``call_soon`` will still be utilized with setting the result or exception of the task 
    even when ``PyTask_Send`` has obtained a result or exception.

    This function returns ``NULL`` if task creation somehow fails or an exception
    was raised upon task creation. 


.. c:function:: int PyTask_Cancel(PyObject* task, PyObject* msg)
    
    cancels the underlying :c:type:`PyTaskObject` type with an optional message, 
    if there is no message to provide the msg can be set to ``NULL``.
    returns ``0`` on success and ``-1`` on error with :exc:`asyncio.InvalidStateError`
    raised if :c:type:`PyTaskObject` has already finished or was cancelled previously.


.. c:function:: int PyTask_Step(PyObject* task, PyObject* arg)

    Full wrapper around ``_asyncio.Task._step`` that allows
    the attached coroutine to be moved with the default built-in 
    stepper mechanism seen with the internal ``TaskStepMethWrapper``.
    Returns ``0`` on success and ``-1`` on error. For lower level
    execution with more direct functionality with better optimization
    options :c:type:`PyTask_Send` should be relied upon instead.


.. c:function:: PY_TASK_SEND_EVENT PyTask_Send(PyObject* task, PyObject* arg, PyTask_Wake* on_wake)

    A partial wrapper around ``_asyncio.Task._step``. 
    It allows the same behaviors as :c:funciton:`PyTask_Step`
    but the user must handle what must come next depending 
    on what event is returned.

    It should return with a :c:type:`PY_TASK_SEND_EVENT`
    which will indicate what the eventloop needs to do next
    including how errors should be handled.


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

.. c:function:: int PyTask_Cancel(PyObject* fut, PyObject* msg)
    
    cancels the underlying :c:type:`PyTaskObject` type with an optional 
    message, if there is no message to provide the msg can be set to ``NULL``.
    returns ``0`` on success and ``-1`` on error with :exc:`asyncio.InvalidStateError`
    raised if :c:type:`PyTaskObject` has already finished or was cancelled previously.


.. c:function:: int PyTask_Check(PyObject* fut)

    Checks if an object is a class or subclass of :c:type:`PyTaskObject`.
    Users should use :c:funciton:`PyAsyncio_IsFuture` if a wider 
    variety of ``Future`` & ``Task`` types can be checked.


.. c:function:: int PyTask_CheckExact(PyObject* fut)

    Checks if an object is a direct class of :c:type:`PyTaskObject`.
    Users should use :c:funciton:`PyAsyncio_IsFuture` if a wider 
    variety of ``Future`` & ``Task`` types can be checked.




Backwards Compatibility
=======================

Backwards compatible C Modules of asyncio with older CPython releases (3.11-3.15)
will be provided as well as for GIL-enabled and GIL-disabled builds via 
under a pypi package name.


Security Implications
=====================

This PEP has no known security concerns.


How to Teach This
=================

The new APIs will be outlined in the C API documentation.
A tutorial on making custom tasks and handling lower level asyncio Futures will be made 
publically avalible in the doucmentation.


Acknowledgements
================

Want to thank Fantix a uvloop maintainer and author 
for the original private discussion as well as Andrew Svetlov
for calling out the apparent problem years ago and Vizonex
for the research done of this problem and attempting to come up
with a reasonable solution.

