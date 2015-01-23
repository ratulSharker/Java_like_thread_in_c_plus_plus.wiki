This is the first tutorial where everything started. Familiarity with the java thread classes will be a plus point to easily understand the following part.

***

To begin with, java provide a built in Thread class which can be used to maintain the concurrency issue in the java program, but in c++ there is no built in Thread class to use. So this repository is here to provide that. If you haven't already through the installation process please check the following link

[Installation](https://github.com/ratulSharker/Java_like_thread_in_c_plus_plus/wiki/Installation-guide)

### In java
Thread class can be used as following:

```java 
class ThreadExample extends Thread{

    public void run(){
        for(int i=0;i<10;i++){
            System.out.println("on different thread " + i);  
        }
    }

    public static void main(String[] args){

        ThreadExample exampleObject = new ThreadExample();
        
		exampleObject.start();
		
		try{
			exampleObject.join();
		}
		catch(InterruptedException exception){
			System.out.println("Thread interrupted");
		}

        System.out.println("main thread waiting complete");

    }
}
```

save the code in file named **ThreadExample.java** then compile it using **javac ThreadExample.java** and run it using **java ThreadExample**. It will output the following

_on different thread 0_<br/>
_on different thread 1_<br/>
_on different thread 2_<br/>
_on different thread 3_<br/>
_on different thread 4_<br/>
_on different thread 5_<br/>
_on different thread 6_<br/>
_on different thread 7_<br/>
_on different thread 8_<br/>
_on different thread 9_<br/>
_main thread waiting complete_<br/>

With the syntactic sugar of the C++ it's far cleaner code. There is an way to do the same thing as the Java Thread class do in C++. Especially it's in C. It's [Pthread](http://en.wikipedia.org/wiki/POSIX_Threads) which manages the concurrency issue in the C. Using this repository we will bring the same concurrency in the C++ and offering some cleaner code.

An example of cleaner C++ is given following:
``` C++
#include <iostream>
using namespace std;
#include "Thread.h"

class ThreadExample implements Thread{
    public:

    void run(){

        for(int i=0;i<10;i++){
            cout<<"on different thread "<<i<<endl;
        }
    }
};

int main(int argc, char* argv[]){
 
    ThreadExample exampleObject;
    exampleObject.start();
    
    exampleObject.join();
    cout<<"main thread waiting complete"<<endl;
    
    return 0;
}
```

It will bring the same output as the java program brought. If you followed installation {provide a link here} process successfully, then you can compile using command line like **g++ Example.cpp Thread.cpp -lpthread** (here assumed that you saved the given code as *Example.cpp*).

### Note:
Here is a new introduced C++ syntactic sugar *implements*. It actually a macro defined in the Thread.h {link it to the Thread.h} like following:

```C++
#define implements public:
```

It actually taking a subclass of the [Thread](https://github.com/ratulSharker/Java_like_thread_in_c_plus_plus/blob/master/Thread.h) class. Thread class has an pure virtual method called *run()* which required to be implemented in order to extending the Thread class in this repository. The all other things are pretty much unchanged.

**Voila** you have created the simplest thread in c++.