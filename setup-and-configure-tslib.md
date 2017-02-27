## install tslib
Apart from building the latest tarball release by `./configure`, `make` and `make install`, tslib is available from the following distributors and their package management:
* [Arch Linux](https://www.archlinux.org/packages/?q=tslib) - `pacman -S tslib`
* [Buildroot](https://buildroot.org/) - `BR2_PACKAGE_TSLIB=y`
* (Debian: [Looking for a sponsor](https://mentors.debian.net/package/tslib) to include it)

## set up environment variables
    TSLIB_TSDEVICE          TS device file name.
                            Default (inputapi):     /dev/input/ts
                            /dev/input/touchscreen
                            /dev/input/event0
                            Default (non inputapi): /dev/touchscreen/ucb1x00
    TSLIB_CALIBFILE         Calibration file.
                            Default: ${sysconfdir}/pointercal
    TSLIB_CONFFILE          Config file.
                            Default: ${sysconfdir}/ts.conf
    TSLIB_PLUGINDIR         Plugin directory.
                            Default: ${datadir}/plugins
    TSLIB_CONSOLEDEVICE     Console device.
                            Default: /dev/tty
    TSLIB_FBDEVICE          Framebuffer device.
                            Default: /dev/fb0

* On Debian, `TSLIB_PLUGINDIR` probably should be `/usr/local/lib/ts`.
* Find your `/dev/input/eventX` touchscreen's event file and either
  - Symlink `ln -s /dev/input/eventX /dev/input/ts` or
  - `export TSLIB_TSDEVICE /dev/input/eventX`
* If you are not using `/dev/fb0`, be sure to set `TSLIB_FBDEVICE`

## configure tslib
This is just an example `/etc/ts.conf` file. Touch samples flow from top to bottom. Use _one_ module_raw that accesses your device, followed by any combination of filter modules.

    module_raw input
    module median depth=3
    module dejitter delta=100
    module linear

see the [filter plugins page](https://github.com/kergoth/tslib/wiki/filter-modules) for available filters and their parameters.

## calibrate the touch screen
Calibration is done by the `linear` plugin, which uses it's own config file `/etc/pointercal`. Don't edit this file manually. It is created by the `ts_calibrate` program:

    # ts_calibrate

The calibration procedure simply requires you to touch the cross on screen, where is appears, as accurate as possible.

## test the filtered input behaviour
You may quickly test the touch behaviour that results from the configured filters, using `ts_test_mt`:

    # ts_test_mt

## use the filtered result in your system
One way to provide your resulting input behaviour to your system, is to use tslib's userspace input driver `ts_uinput`:

    # ts_uinput -d

`-d` make the program return and run as a daemon in the background. Inside of `/dev/input/` there now is a new input event device, which provides your configured input. You can even use a script like `tools/ts_uinput_start.sh` to start the ts_uinput daemon and create a defined `/dev/input/ts_uinput` symlink.

Remember to set your environment and configuration for ts_uinput, just like you did for ts_calibrate or ts_test_mt.