The Euler is a tool to compute rotations

## Import

```javascript
import { Euler } from "noobgl-euler";
```

## Constructor

```javascript
new Euler(x, y, z, order);
```

* `x` (optional) rotation angle along x axis in radian (default 0).

* `y` (optional) rotation angle along y axis in radian (default 0).

* `z` (optional) rotation angle along z axis in radian (default 0).

* `order` (optional) order in which to compute rotations (default `XYZ`).
  - `XYZ` `XZY` `YXZ` `YZX` `ZXY` `ZYX`