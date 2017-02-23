### tslib
is an abstraction layer for touchscreen events, as well as a filter stack for the manipulation of those events.

### [instructions how to use tslib in your system](https://github.com/kergoth/tslib/wiki/setup-and-configure-tslib).

### background
All real work is done in plugins (modules) listed in `ts.conf`. There are "**hardware access plugins**" (`module_raw`) for a wide range of touch screen devices. For touchscreen device drivers using the input event system, there is the `module_raw input`.

Input samples flow from `ts.conf`'s top to bottom. So, below one `module_raw` you may list any number of "**filter plugins**" that will be applied in order, for example `module dejitter` or `module median`. 

Here's a short introductory presentation:

[![FOSDEM 2017 - tslib](https://fosdem.org/2017/support/promote/box.png)]
(https://video.fosdem.org/2017/H.2215/tslib.vp8.webm)