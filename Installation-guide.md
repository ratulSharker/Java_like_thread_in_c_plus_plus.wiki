# Installation Guide:

There are different platform where we can run C++ program. Major platforms are described following

### 1.  Windows.
### 2.  Linux.
### 3.  Macintosh.

We will describe the installation in two part. First part is about the installation of the "pthread" in your system, the second one is the "Thread" we have made.

***
## Part 1 (installation of pthread)
Everything you need is the **g++**, then if you installed **pthread** on your system, then you are good to go. All the platform's installation guide provided following.

### 1.  Windows:
We followed the [MingGW](http://en.wikipedia.org/wiki/MinGW) for windows. All we need is a pthread installed MinGW C++ environment. Download the [MinGW installer](http://sourceforge.net/projects/mingw-w64/). Follwoing screenshot is attached to show what to download

![Downloading the installer for windows](https://fbcdn-sphotos-b-a.akamaihd.net/hphotos-ak-xpf1/v/t1.0-9/s720x720/10806427_841208722606173_4765609019036662661_n.jpg?oh=3baf67a9bb31d44512fed774e7d1f0f5&oe=556C8D0F&__gda__=1428623794_15a8d1e0e774c537fcb08b3acb1a0245)

run the installer then you will see something like following

![Running the installer]
(https://fbcdn-sphotos-d-a.akamaihd.net/hphotos-ak-prn1/v/t1.0-9/s720x720/10931333_841208725939506_7772941851878307270_n.jpg?oh=aa0298defa80adb8ee6063805b8db8a4&oe=5528751D&__gda__=1433173944_c9543bf8226746d4f983358478c74c2a)

For example if you installed to minGW at "C:\Program Files (x86)\mingw-w64\i686-4.9.2-posix-dwarf-rt_v3-rev1\mingw32" then goto the "bin" folder. You need to add the "bin" folder to **Environment variable**. To check is everything is correctly installed type the following programme

```C
#include <stdio.h>
#include <pthread.h>

void *printer(void* args)
{
    int i=0;
    for(i=0;i<10;i++)
    {
        printf("hello %d\n", i);
    }
}

int main(int argc, char* argv[])
{
    pthread_t p;
    pthread_create(&p, NULL, printer, NULL);
    pthread_join(p, NULL);

    printf("returned to main thread...");
    return 0;
}

```
save the code file named **test.c** and locate the file using command line and type **gcc test.c -lpthread** it will make a executable in the same directory named **a.exe**. Run the executable using **a.exe**. If everything is alright with the installation then it will output the following:

_hello 0_<br/>
_hello 1_<br/>
_hello 2_<br/>
_hello 3_<br/>
_hello 4_<br/>
_hello 5_<br/>
_hello 6_<br/>
_hello 7_<br/>
_hello 8_<br/>
_hello 9_<br/>
_returned to main thread..._<br/>

### 2.  Linux:
Linux is by default comes with a pre-installed C/C++ installed in it. To check is it already installed on your linux system type **gcc** in terminal, it will output the following:

_gcc: no input file._<br/>

type **g++** in terminal, it will output the following:

_g++: no input file._<br/>

If you sees something like the following on your equivalent linux distribution

![Linux terminal showing the existence of gcc](https://fbcdn-sphotos-f-a.akamaihd.net/hphotos-ak-xfp1/v/t1.0-9/p180x540/10917125_841217239271988_6976143614427402969_n.jpg?oh=b5e4c264d39cc1c89bf44d5838aca142&oe=55329FDE&__gda__=1429306350_4c9b06add3413533267500eef095fac3)

i have used [DSL](http://www.damnsmalllinux.org/) (Damn small linux) on [Virtual box](https://www.virtualbox.org/)
to demonstrate the linux portion. You can follow any of the standard linux distribution (ex. ubuntu, linux-mint, centos).

If you come up with that the C/C++ isn't installed on your linux system, type **sudo apt-get install g++** in terminal. It may required a password to accomplish the installation. Then check your system as above is the C/C++ is installed correctly.

Another definite test as windows platform is to write and run an test program, like following:

```C
#include <stdio.h>
#include <pthread.h>

void *printer(void* args)
{
    int i=0;
    for(i=0;i<10;i++)
    {
        printf("hello %d\n", i);
    }
}

int main(int argc, char* argv[])
{
    pthread_t p;
    pthread_create(&p, NULL, printer, NULL);
    pthread_join(p, NULL);

    printf("returned to main thread...");
    return 0;
}

```
save the code file named **test.c** and locate the file using terminal and type **gcc test.c -lpthread** it will make a executable in the same directory named **a.out**. Run the executable using **./a.out**. If everything is alright with the installation then it will output the following:

_hello 0_<br/>
_hello 1_<br/>
_hello 2_<br/>
_hello 3_<br/>
_hello 4_<br/>
_hello 5_<br/>
_hello 6_<br/>
_hello 7_<br/>
_hello 8_<br/>
_hello 9_<br/>
_returned to main thread..._<br/>

Thus you are ensured that your linux platform is good to go.

### 2.  Macintosh:


***
## Part 2 (Running the source)
