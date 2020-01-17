Basically, as far as I know. There are multiple ways to build run your own developed C/C++ application on Android. For all the ways, you need root privileges. 
  
Way 1: You need Android Studio (AS) + NDK. You make an APK wrapping your C++ application. You need to deal with Java. `adb push` you APK to the phone and run as an APP on your phone.  You will have a GUI then. This is the most common way. You may found tons of resources for Way 1.  

Way 2: Cross compile (which here basically means you compile it on your x86 PC with the target ARM ISA to allow it later run on ARM based phone). You will need NDK toolkit, `adb push` the executable in to Android phone. You do not need to deal with Java and an APP, but run your executable on command line mode. You may not need AS but it is nice to have. See following for more details.

Way 3: Most hacked way. No AS + NDK involved. Install like a terminal APP on your phone and "sudo apt-get software" in Android. Build everything in side Android like on a regular Linux. I do not know Way 3.   

I will talk about Way 2 only. 


# Step 1. Preparing. 

## 1.1 Install NDK (like me through Android Studio's SDK). You can also download NDK separately not through AS. 

Locate your ndk-bundle. 
On my win10. It is `C:\Users\tim.dong\AppData\Local\Android\Sdk\ndk`
On my Linux. It is `/home/tim/Android/Sdk/ndk-bundle`

Take a loot what your have in your armory.  like `cd `C:\Users\tim.dong\AppData\Local\Android\Sdk\ndk\21.0.6113669\platforms\android-29\arch-arm64\usr\lib`. 
It has tons of useful *.so you will need to link. 
Notice here, the android's bionic libc.so (mine is 264K) is much smaller than Linux standard c library (which is glibc usually as /usr/lib/x86_64-linux-gnu/libc.so.6). 

The compiler are in `C:\Users\tim.dong\AppData\Local\Android\Sdk\ndk\21.0.6113669\toolchains\aarch64-linux-android-4.9\prebuilt\windows-x86_64`


You need to download/install Android Studio (AS) your WIN10 PC or Linux or Mac. Be familiar with AS build. 



# Step 2. Push your build APP to the phone and deploy it on the phone. 

On the bottom of your AS.There is a terminal.  Use the "adb" tool like mine.    

`C:\Users\tim.dong\AppData\Local\Android\Sdk\platform-tools>adb devices -l`
will list all the devices. Be familiar with how to use adb.

You must have rooted the phone, enter the phone by 

`C:\Users\tim.dong\AppData\Local\Android\Sdk\platform-tools>adb shell`

Take a look the *.so by `cd /system/lib64`. Many basic libraries are here, like libc.so  libblas.so

type `su` to get root privilege. 

the libOpenCL.so however is in `/vendor/lib64` on my Galaxy phone. 
chmod 755 your_application
