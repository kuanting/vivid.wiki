|      | API Name       | Parameters                    | Description |
|------|----------------|-------------------------------|-------------|
| bool | isHit          |                               | Return if the vehicle has hit something |
| void | resetLocation  |                               | Reset vehicle to the default spawn location in a map |
| void | getLocation    |                               | Get vehicle's current location. Return [x, y, z] in centimeter|
| void | getRotation    |                               | Get vehicle's current direction. return [roll, yaw, pitch] in degree|
| bool | moveByDistance | (float dx, float dy, float dz)| Move vehicle by specific distance (in centimeter) |
| bool | turnByDegree   | (float degree)                | Turn vehicle by degree on Yaw axis |  
| bool | createMapObject| (int obj_type, float x, float y, float z) | Spawn an object at specific location. The objects are 0: chair, 1: table, 2: door, 3: dresser, 4: stairs |
| list | simGetImages   | (list of ImageRequest)        | Camera control. Return list of compressed png byte array. See [Tutorial 2: Capture Screens](https://github.com/kuanting/vivid/wiki/Tutorial-2:-Capture-Screens) for more details. |