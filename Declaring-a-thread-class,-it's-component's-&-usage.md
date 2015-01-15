This is the first tutorial where everything started. Familliarity with the java thread classes will be a plus point to easily understand the following part.

***

To begin with, java provide a built in Thread class which can be used to maintain the concurrency issue in the java programme, but in c++ there is no built in Thread class to use. So this repository is here to provide that. If you haven't already through the installation process please check the following link


.....{provide a link to the installation page}

### In java
Thread class can be used as following...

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


