|      | API Name       | Parameters                    | Description |
|------|----------------|-------------------------------|-------------|
| bool | isHit          |                               | Return if the vehicle has hit something |
| void | resetLocation  |                               | Reset vehicle to the default spawn location in a map |
| void | setLocation    | (float x, float y, float z)   | Set vehicle to specific location  |
| bool | moveByDistance | (float dx, float dy, float dz)| Move vehicle by specific distance (meter)|
| bool | turnByDegree   | (float degree)                | Turn vehicle by degree on Yaw axis |  
| bool | createMapObject| (int obj_type, float x, float y, float z) | Spawn a object at specific location. The objects are 0: chair, 1: table, 2: door, 3: dresser, 4: stairs |
