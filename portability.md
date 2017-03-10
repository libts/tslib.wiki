## libts and filter plugins (`module`s)
This is the most portable core part. What exacltly are we talking about:

`./configure --disable-option-checking --disable-dependency-tracking --disable-tools --disable-ucb1x00 --disable-corgi --disable-collie --disable-h3600 --disable-mk712 --disable-arctic2 --disable-tatung --disable-dmc --disable-input --disable-touchkit --disable-galax --disable-waveshare`

This builds provides libts and all filters as _shared libraries_, tested under the following operating systems. Please note that test programs that _use_ the library may not be built on all systems, see below.
  - **GNU / Linux**
  - **Android / Linux**
  - **FreeBSD**
  - **Haiku**
  - Mac OS X (?)
  - Win32 (?)
  - Hurd (?)

## input plugins (`module_raw`)
This makes the thing usable in the read world. With this, you have the tslib API to use it with a device.
* `input` - evdev input system (many most devices' drivers) should run on
  - GNU / Linux
  - Android / Linux
  - FreeBSD
  - Haiku `./configure --disable-input --disable-galax --disable-touchkit`

Writing your own plugin is quite easy, in case an existing one doesn't fit.

## test program and tools
 * GNU / Linux - all
 * FreeBSD - all (?)
 * Android / Linux - all (?)
 * Haiku - ts_print, ts_print_raw, ts_finddev

help porting missing programs!

## libts user plugin (a program that uses the tslib API)
This can be _any third party program_, using tslib's API. For Linux, we include `ts_uinput`, but Qt, X11 or anything else can use tslib's API.