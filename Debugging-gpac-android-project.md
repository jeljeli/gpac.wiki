# Using gdbserver and gdb in the gpac android project
## Configuration 
1. In android manifest add `android:debuggable="true"`
2. In gpac_build android add the option `NDK_DEBUG=1` to `ndk-build` command
3. In Application.mk replace APP_OPTIM := release with APP_OPTIM := debug
4. In Android.mk add the code below to ensure that the build will not be stripped:
   `ifeq ($(APP_OPTIM),debug)
      cmd-strip := 
    endif`
5. adb pull /system/bin/app_process (or on 64 bit devices adb pull /system/bin/app_process32 and adb pull /system/bin/app_process64)

## Start gdbserver
1. Copy gdbserver from android-ndk/prebuilt/android-arm/gdbserver/gdbserver to osmo4_android_studio/app/src/main/libs/armeabi-v7a/gdbserver.so
2. build binary and run Osmo4
3. `adb forward tcp:5039 localfilesystem:/data/data/com.gpac.Osmo4/debug-pipe`
4. `adb shell ps` to find Osmo4 PID
5.  `adb shell run-as com.gpac.Osmo4 lib/gdbserver.so +debug-pipe --attach <Osmo4 PID>`

## Start gdb client
1. `cd android-ndk/prebuilt/<arch>/bin` for example if we run gdb from windows "arch"=windows-x86_64
2. `gdb <path of app_process>`
3. `target remote :5039`
4. `set solib-search-path obj/local/armeabi-v7a`