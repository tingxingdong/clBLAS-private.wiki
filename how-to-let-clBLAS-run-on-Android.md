Basically, as far as I know. There are multiple ways to build run your own developed C/C++ application on Android. For all the ways, you need root privileges.
  
Way 1: Build through Android Studio (AS) and make an APK wrapping it. `adb push` to APK and run as an APP on your phone.  You may have a GUI then. This is the most common way. You may found tons of resources for Way 1.  

Way 2: Build through NDK toolkit, cross compile and `adb push` the executable in to Android phone. You not need to have an APP but run your executable on command line mode.

Way 3: (most hacked). No AS involved. Install like a terminal APP on your phone and "sudo apt-get softwares" in Android. Build everything in side Android like on a regular Linux. I do not know Way 3.   

I will talk about Way 2 only. 

# Step 1. Build clBLAS for Android (ARM) device. 

Notice, it is **for not on** Android Device. 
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

