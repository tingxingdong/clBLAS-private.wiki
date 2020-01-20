Basically, as far as I know. There are multiple ways to build / run your own developed C/C++ application on Android. For all the ways, you need root privileges. Readers are assumed to know how to connect to your phone to a PC and be familiar with adb tools which is to manipulate your phone by your PC. 
  
Way 1: You need Android Studio (AS) + NDK. You make an APK wrapping your C++ application. You need to deal with Java. `adb push` you APK to the phone and run as an APP on your phone.  You will have a GUI then. This is the most common way. You may found tons of resources for Way 1.  

Way 2: Cross compile (which here basically means you compile it on your x86 PC with the target ARM ISA to allow it later run on ARM based phone). You will need NDK toolkit, `adb push` the executable in to Android phone. You do not need to deal with Java and an APP, but run your executable on command line mode. You may not need AS but it is nice to have. See following for more details.

For Way 2. 

There are three main ways to build code with the NDK:

The Make-based ndk-build.
CMake.
Standalone toolchains for integration with other build systems, or use with configure-based projects.

Way 3: Most hacked way. No AS + NDK involved. Install like a terminal APP on your phone and "sudo apt-get software" in Android. Build everything in side Android like on a regular Linux. I do not know Way 3.   

I will talk about Way 2 **only**. 


# Step 1. Preparing (you can skip if you are familiar with cross-compile but only want to focus on clBLAS). 

## 1.1 Install NDK (like me through Android Studio's SDK). You can also download NDK separately not through AS. 

Locate your ndk-bundle. 
On my win10. It is `C:\Users\tim.dong\AppData\Local\Android\Sdk\ndk`
On my Linux. It is `/home/tim/Android/Sdk/ndk-bundle`

Take a loot what your have in your armory.  like `cd `C:\Users\tim.dong\AppData\Local\Android\Sdk\ndk\21.0.6113669\platforms\android-29\arch-arm64\usr\lib`. 
It has tons of useful *.so you will need to link. 
Notice here, the android's bionic libc.so (mine is 264K) is much smaller than Linux standard c library (which is glibc usually as /usr/lib/x86_64-linux-gnu/libc.so.6). 

The compiler are in `C:\Users\tim.dong\AppData\Local\Android\Sdk\ndk\21.0.6113669\toolchains\aarch64-linux-android-4.9\prebuilt\windows-x86_64`


You need to download/install Android Studio (AS) your WIN10 PC or Linux or Mac. Be familiar with AS build. 

## Step 1.2 There are three main ways to build code with the NDK:

(1) The Make-based ndk-build.

(2) CMake.

(3) Standalone toolchains for integration with other build systems, or use with configure-based projects.

Here, we only use CMake, since clBLAS only deal with CMake. 

# Step 2. Push your build exe to the phone and run it on the phone. 

On the bottom of your AS.There is a terminal.  Use the "adb" tool like mine.    

`C:\Users\tim.dong\AppData\Local\Android\Sdk\platform-tools>adb devices -l`
will list all the devices. Be familiar with how to use adb.

You must have rooted the phone, enter the phone by 

`C:\Users\tim.dong\AppData\Local\Android\Sdk\platform-tools>adb shell`

Take a look the *.so by `cd /system/lib64`. Many basic libraries are here, like libc.so  libblas.so

type `su` to get root privilege. 

the libOpenCL.so however is in `/vendor/lib64` on my Galaxy phone. 
`chmod 755 your_application`

adb push hello /dev/sample/

这里要上传的目录必须是root用户所有的。

然后就是运行程序，可以在adb shell里测试

adb shell

cd /dev/sample/

chmod 777 hello

./hello

或者在手机上安装超级终端，在终端里运行

./hello