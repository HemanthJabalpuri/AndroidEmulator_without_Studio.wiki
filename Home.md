Welcome to the AndroidEmulator_without_Studio wiki!

**Android SDK**

First we have to download Android SDK, which is able to run emulator.
There are different versions of this, which run differently

[commandline-tools 3.0](https://dl.google.com/android/repository/commandlinetools-linux-6858069_latest.zip)

This is the latest one as of this writing.

We need to use `sdkmanager` command line tool for downloading all.

Emulator needs to be installed separately from it.

[25.2.5](http://dl-ssl.google.com/android/repository/tools_r25.2.5-linux.zip) which is last version with `android` tool which is both used as command line and gui. Also `emulator is embedded in it.

May be it will support upto Android 7.x.x Nougat with SDK size of ~265MiB

[24.3.4](https://dl-ssl.google.com/android/repository/tools_r24.3.4-linux.zip)

It will support upto Android 6.0 Marshmallow with SDK size of ~295MiB

[22.3](https://dl-ssl.google.com/android/repository/tools_r22.3-linux.zip) - [22.6.4](https://dl-ssl.google.com/android/repository/tools_r22.6.4-linux.zip)

It will support upto Android 4.4 KitKat with SDK size of ~97MiB

[19](https://dl-ssl.google.com/android/repository/tools_r19-linux.zip)

It is with size ~28MiB and may support upto Android 4.0 Ice Cream Sandwich.


**Platforms and System Images**

Upto Android 3.2.x(13) Honeycomb, system images are available in platform zip.

After that we have to download platform.zip and system-image zip separately.

Upto Android API 6, there are different files for different os.

Links:-

- [1.1(2)](http://dl-ssl.google.com/android/repository/android-1.1_r1-linux.zip)
- [1.5(3)](http://dl-ssl.google.com/android/repository/android-1.5_r04-linux.zip)
- [1.6(4)](http://dl-ssl.google.com/android/repository/android-1.6_r03-linux.zip)
- [2.0(5)](http://dl-ssl.google.com/android/repository/android-2.0_r01-linux.zip)
- [2.0.1(6)](http://dl-ssl.google.com/android/repository/android-2.0.1_r01-linux.zip)
- [2.1(7)](http://dl-ssl.google.com/android/repository/android-2.1_r03-linux.zip)
- [2.2(8)](http://dl-ssl.google.com/android/repository/android-2.2_r03-linux.zip)
- [2.3(9)](http://dl-ssl.google.com/android/repository/android-2.3.1_r02-linux.zip)
- [2.3.3(10)](http://dl-ssl.google.com/android/repository/android-2.3.3_r02-linux.zip)
  - [Full-with armv7](http://dl-ssl.google.com/android/repository/android-2.3.3_r02-linux.zip)
  - [armv7](https://dl.google.com/android/repository/sys-img/android/armeabi-v7a-10_r05.zip)
  - [x86](https://dl.google.com/android/repository/sys-img/android/x86-10_r05.zip)
- [3.0(11)](http://dl-ssl.google.com/android/repository/android-3.0_r02-linux.zip)
- [3.1(12)](http://dl-ssl.google.com/android/repository/android-3.1_r03-linux.zip)
- [3.2(13)](http://dl-ssl.google.com/android/repository/android-3.2_r01-linux.zip)
- [4.0(14)](https://dl.google.com/android/repository/android-14_r04.zip)
  - [armv7](http://dl-ssl.google.com/android/repository/sysimg_armv7a-14_r02.zip)
- [4.0.3(15)](https://dl.google.com/android/repository/android-15_r05.zip)
  - [armv7](https://dl.google.com/android/repository/sys-img/android/armeabi-v7a-15_r05.zip)
  - [x86](https://dl.google.com/android/repository/sys-img/android/x86-15_r05.zip)
- [4.1(16)](https://dl.google.com/android/repository/android-16_r05.zip)
  - [armv7](https://dl.google.com/android/repository/sys-img/android/armeabi-v7a-16_r06.zip)
  - [x86](https://dl.google.com/android/repository/sys-img/android/x86-16_r06.zip)
  - [mips](https://dl.google.com/android/repository/sys-img/android/sysimg_mips-16_r04.zip)
- [4.2(17)](https://dl.google.com/android/repository/android-17_r03.zip)
  - [armv7](https://dl.google.com/android/repository/sys-img/android/armeabi-v7a-17_r06.zip)
  - [x86](https://dl.google.com/android/repository/sys-img/android/x86-17_r04.zip)
  - [mips](https://dl.google.com/android/repository/sys-img/android/sysimg_mips-17_r01.zip)
- [4.3(18)](https://dl.google.com/android/repository/android-18_r03.zip)
  - [armv7](https://dl.google.com/android/repository/sys-img/android/armeabi-v7a-18_r05.zip)
  - [x86](https://dl.google.com/android/repository/sys-img/android/x86-18_r04.zip)
- [4.4(19)](https://dl.google.com/android/repository/android-19_r04.zip)
  - [armv7](https://dl.google.com/android/repository/sys-img/android/armeabi-v7a-19_r05.zip)
  - [x86](https://dl.google.com/android/repository/sys-img/android/x86-19_r06.zip)
- [5.0(21)](https://dl.google.com/android/repository/android-21_r02.zip)
  - [armv7](https://dl.google.com/android/repository/sys-img/android/armeabi-v7a-21_r04.zip)
  - [x86_64](https://dl.google.com/android/repository/sys-img/android/x86_64-21_r05.zip)
  - [x86](https://dl.google.com/android/repository/sys-img/android/x86-21_r05.zip)
- [5.1(22)](https://dl.google.com/android/repository/android-22_r02.zip)
  - [armv7](https://dl.google.com/android/repository/sys-img/android/armeabi-v7a-22_r02.zip)
  - [x86_64](https://dl.google.com/android/repository/sys-img/android/x86_64-22_r06.zip)
  - [x86](https://dl.google.com/android/repository/sys-img/android/x86-22_r06.zip)
- [6.0(23)](https://dl.google.com/android/repository/platform-23_r03.zip)
  - [armv7](https://dl.google.com/android/repository/sys-img/android/armeabi-v7a-23_r06.zip)
  - [x86_64](https://dl.google.com/android/repository/sys-img/android/x86_64-23_r10.zip)
  - [x86](https://dl.google.com/android/repository/sys-img/android/x86-23_r10.zip)

**Running Emulator**

Now I will show you how to install Android 4.1(16) Jelly Bean.

Download Android SDK 22.6.4 from https://dl-ssl.google.com/android/repository/tools_r22.6.4-linux.zip

Make a folder with some name like `AndroidSDK`

Unzip it in that folder. Structure will be AndroidSDK/tools

Download 4.1 platform zip from http://dl-ssl.google.com/android/repository/android-16_r03.zip

Unzip it in the same folder AndroidSDK. Structure will be AndroidSDK/platforms

Download 4.1 System Image from http://dl-ssl.google.com/android/repository/sysimg_armv7a-16_r03.zip

Make a folder called `images` like AndroidSDK/platforms/android-4.1.2/images

Unzip the sysimg zip in `images` folder. Structure will be AndroidSDK/platforms/android-4.1.2/images/armv7

Execute AndroidSDK/tools/android

Go to Tools menu => select Manage AVDs => select `Create/New` and go through it.

Select the created AVD and click on `Start`
