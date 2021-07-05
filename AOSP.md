# Setup repo
https://source.android.com/setup/develop#installing-repo

https://back2basics.io/2020/05/creating-a-android-aosp-build-machine-on-ubuntu-20-04/

## Build environment
(Ubuntu 20.04)
```
sudo apt install openssh-server screen python git openjdk-8-jdk android-tools-adb bc bison \
build-essential curl flex g++-multilib gcc-multilib gnupg gperf imagemagick lib32ncurses-dev \
lib32readline-dev lib32z1-dev liblz4-tool libncurses5-dev libsdl1.2-dev libssl-dev \
libxml2 libxml2-utils lzop pngcrush rsync schedtool squashfs-tools xsltproc yasm zip zlib1g-dev \
libtinfo5 libncurses5 libc6-dev-i386 lib32ncurses5-dev x11proto-core-dev libx11-dev libgl1-mesa-dev unzip fontconfig
```
(Ubuntu 18.04)
```
sudo apt install git-core gnupg flex bison build-essential zip curl zlib1g-dev gcc-multilib g++-multilib libc6-dev-i386 lib32ncurses5-dev x11proto-core-dev libx11-dev lib32z1-dev libgl1-mesa-dev libxml2-utils xsltproc unzip fontconfig
```

## Installing repo
```
mkdir ~/bin
PATH=~/bin:$PATH

curl https://storage.googleapis.com/git-repo-downloads/repo > ~/bin/repo
chmod a+x ~/bin/repo

gpg --keyserver hkps://keyserver.ubuntu.com --recv-key 8BB9AD793E8E6153AF0F9A4416530D5E920F5C65
curl https://storage.googleapis.com/git-repo-downloads/repo.asc | gpg --verify - ~/bin/repo
```
or
```
sudo wget 'https://storage.googleapis.com/git-repo-downloads/repo' -P /usr/local/sbin/
sudo chmod a+x /usr/local/sbin/repo
```

## Downloading the Source
https://source.android.com/setup/build/downloading
```
mkdir WORKING_DIRECTORY
cd WORKING_DIRECTORY
```
```
git config --global user.name Your Name
git config --global user.email you@example.com
```
```
repo init -u https://android.googlesource.com/platform/manifest
repo init -u https://android.googlesource.com/platform/manifest -b master
repo init -u https://android.googlesource.com/platform/manifest -b master --partial-clone --clone-filter=blob:limit=10M
```
or
```
repo init -u https://android.googlesource.com/platform/manifest -b android-9.0.0_r61
repo init -u https://android.googlesource.com/platform/manifest -b android-9.0.0_r61 --partial-clone --clone-filter=blob:limit=10M
```

```
repo sync -j8
repo sync -c -j8
```
Installation size: ~80 GB

## Install proprietary drivers
https://developers.google.com/android/driverscc
```
wget https://dl.google.com/dl/android/aosp/google_devices-redfin-rd1a.200810.020-3940ace1.tgz
wget https://dl.google.com/dl/android/aosp/qcom-redfin-rd1a.200810.020-e99cf7f8.tgz
```
```
tar -xzf qcom*
tar -xzf google_devices*
```
```
./extract-google_devices-walleye.sh
./extract-qcom-walleye.sh
```

## Building Android
```
source build/envsetup.sh

hmm

lunch
lunch aosp_x86_64-eng
lunch aosp_car_x86_64-userdebug

m -j8

emulator
emulator -no-snapshot-load
emulator -show-kernel -verbose -writable-system
```
Target image path
```
~/aosp/out/target/product/generic_x86_64
~/aosp/out/target/product/generic_car_x86_64
```
# Prebuilt Apps
Put apk, Android.mk in:
```
~/aosp/packages/apps/Car/<AppName>/
```
Add the product to:

~/aosp/packages/services/Car/car_product/build/car.mk
```
PRODUCT_PACKAGES += MyDice
```

# Boot animation
Prepare pngs in parts

Prepare desc.txt

https://android.googlesource.com/platform/frameworks/base/+/master/cmds/bootanimation/FORMAT.md

And zip all into a zip file
```
zip -r -Z store bootanimation.zip desc.txt part0 part1 part2 part3
```
```
~/aosp/packages/services/Car/car_product/bootanimations/bootanimation-832.zip
```
Add the zip to:

~/aosp/packages/services/Car/car_product/build/car.mk
```
# Boot animation
PRODUCT_COPY_FILES += \
    packages/services/Car/car_product/bootanimations/bootanimation-832.zip:system/media/bootanimation.zip
```