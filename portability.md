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

* TODO list the others. They all run on Linux, but where else?

Writing your own plugin is quite easy, in case an existing one doesn't fit.

## test program and tools
 * GNU / Linux - everything
 * FreeBSD - everything (?)
 * Android / Linux - everything (?)

### `ts_calibrate` and `ts_test` / `ts_test_mt`
graphical calibration of the `linear` filter plugin, and graphical test programs.

TODO ./configure setup we are talking about

They run on
* GNU / Linux
* FreeBSD
* Android / Linux

## libts user plugin (a program that uses the tslib API)
This can be _any third party program_, using tslib's API. so this is of course not a tslib internal plugin.
* `ts_uinput` (TODO ./configure setup) should run on
  - Linux
  - FreeBSD (?)