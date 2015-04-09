Welcome to the Java_like_thread_in_c_plus_plus wiki!

## Goal
1. Provide a java like api (not total possible for syntactical issue but as far as possible)
    * provide Java's extend like feature.
    * provide a run method to implement.
    * making java's anonymous class like syntactic sugar :) (only run method implementation with minimal extra code) 
    * making simple & effective documentation for using these source code
    * making the whole thing platform independent.

## So far implemented
1. Five method is already implemented
    * <code>start()</code>
    * <code>sleep()</code>
    * <code>join()</code>
    * <code>stop()</code>
    * <code>getID()</code> (equivalent of name of each thread in java here a different idea of getting the thread id -- no setID is supported. As the name suggested the ID of each thread is different)
    * <code>wait()</code> (control a thread object externally (make it wait)).
    * <code>notify()</code> (wake up a thread object which was waiting).
    * <code>WAIT()</code> (declared in [ControlledSynchronizer](https://github.com/ratulSharker/Java_like_thread_in_c_plus_plus/blob/master/ControlledSynchronizer.h))
    * <code>STOP_WAITED()</code> (declared in [ControlledSynchronizer](https://github.com/ratulSharker/Java_like_thread_in_c_plus_plus/blob/master/ControlledSynchronizer.h)))

    These feature are already implemented. A simple Synchronization is provided ([UnControlled](https://github.com/ratulSharker/Java_like_thread_in_c_plus_plus/blob/master/UnControlledSynchronizer.h) /  [Controlled](https://github.com/ratulSharker/Java_like_thread_in_c_plus_plus/blob/master/ControlledSynchronizer.h) ) provided so that without knowing the underlying pthread code anyone could use synchronization feature effectively.