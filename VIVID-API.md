We provide a python example that shows how to use VIVID API [here](https://github.com/kuanting/vivid/blob/master/python_example/VividClient.py).

## isHit()
Return `True` when the vehicle collides with something.

**Return** <br/>
boolean

## resetLocation()
Reset the vehicle to the default spawn point in a map.

**Return** <br/>
boolean

## getLocation()
Get vehicle's current location.

**Return** <br/>
float: x, y, z

## setLocation(*float x*, *float y*, *float z*)
Set vehicle's location.

**Return** <br/>
float: x, y, z

## getRotation()
Get vehicle's current direction.

**Return** <br/>
float: roll, yaw, pitch

## moveByDistance( *float dx*, *float dy*, *float dz* )
Move vehicle by specific distance (in centimeter).

**Parameter** <br/>
Move along axes in centimeter. <br/>

**Return** <br/>
void


## turnByDegree( *float degree* )
Turn vehicle by degree on Yaw axis.

**Parameter** <br/>
float: degree

**Return** <br/>
void

## createMapObject( *int obj_type*, *float x*, *float y*, *float z* )
Spawn an object at specific location (in centimeter).

**Parameter** <br/>
int: obj_type (**-1**:fire **0**:chair **1**:table **2**: bookshelf **3**: door **4**: stair)<br/>
float: x <br/>
float: y <br/>
float: z 

**Return** <br/>
void

## simGetImages( *ImageRequest img_request_list* )
Camera control. 

**Return** <br/> 
list of compressed png byte array

## loadMap(int mapID)
Return **True** when the map can be reloaded. Note that the client will be disconnected and need to reconnect back after the new map is reloaded.

**Return** <br/>
boolean

## getMapNames()
Return **['map1', 'map2', ...]**, the list of map names

**Return** <br/>
List of map names