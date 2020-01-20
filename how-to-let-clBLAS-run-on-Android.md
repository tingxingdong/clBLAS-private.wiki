Read this [page](https://github.com/tingxingdong/clBLAS-private/wiki/build-C-C---application-and-run-on-Android) first to get an idea how to build C/C++ on Android. I am using the Method 2 as in this page. 

Also read [NDK build](https://developer.android.com/ndk/guides/build) first. I am using the CMake build here.  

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