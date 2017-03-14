## libts and filter plugins (`module`s)
This is the hardware independent core part.

This builds provides _libts and all filter modules_ as _shared libraries_, tested under the following operating systems. Please note that test programs that _use_ the library may not be built on all systems, see below.
  - **GNU / Linux**
  - **Android / Linux**
  - **FreeBSD**
  - **Haiku**
  - Mac OS X (?)
  - **Win32**
  - Hurd (?)

## input plugins (`module_raw`)
This makes the thing usable in the read world. With this, you have the tslib API to use it with a device. See the configure.ac file for the possible configuration of the platforms.
  - GNU / Linux - all
  - Android / Linux - all
  - FreeBSD - almost all
  - Haiku - some
  - Windows - non yet

Writing your own plugin is quite easy, in case an existing one doesn't fit.

## test program and tools
 * GNU / Linux - all
 * FreeBSD - all (?)
 * Android / Linux - all (?)
 * Haiku - ts_print, ts_print_raw, ts_finddev
 * Windows - ts_print.exe, ts_print_raw.exe

help porting missing programs!

## libts user plugin
This can be _any third party program_, using tslib's API. For Linux, we include `ts_uinput`, but Qt, X11 or anything else can use tslib's API.