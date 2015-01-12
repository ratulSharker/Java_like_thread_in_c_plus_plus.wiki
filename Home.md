Welcome to the Java_like_thread_in_c_plus_plus wiki!

## Goal
1. provide a java like api (not total possible for syntactical issue but as far as possible)
    * provide Java's extend like feature.
    * provide a run method to implement.
    * making java's anonymous class like syntactic sugar :) (only run method implementation with minimal extra code) 
    * making simple & effective documentation for using these source code
    * making the whole thing platform independent

## So far implemented
1. five method is already implemented
    * start()
    * sleep(int millis)
    * join()
    * stop()
    * getID() (equivalent of name of each thread in java here a different idea of getting the thread id -- no setID is supported. As the name suggested the ID of each thread is different)

    these feature are already implemented, further wait(), notify(), notifyAll() or equivalent method will be available soon. A simple Synchronization way will be provided so that without knowing the underlying pthread code anyone could use synchronization feature effectively.
