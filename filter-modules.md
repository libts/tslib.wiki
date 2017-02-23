### `module dejitter`
Removes jitter on the X and Y co-ordinates. This is achieved by applying a weighted smoothing filter. The latest samples have most weight; earlier samples have less weight. This allows to achieve 1:1 input->output rate. See [Wikipedia](https://en.wikipedia.org/wiki/Jitter#Mitigation) for some general theory.
#### Parameters:

* `delta`

   Squared distance between two samples ((X2-X1)^2 + (Y2-Y1)^2) that defines the 'quick motion' threshold. If the pen moves quick, it is not feasible to smooth pen motion, besides quick motion is not precise anyway; so if quick motion is detected the module just discards the backlog and simply copies input to output.


### `module pthres`
TODO

### `module median`
TODO

### `module debounce`
TODO

### `module skip`
TODO

### `module linear`
TODO