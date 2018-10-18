We provide a python client that shows how to use VIVID API [here](https://github.com/kuanting/vivid/blob/master/python_example/VividClient.py).

**Note:** Each function call that will change the environment state should add a short delay after the function returns to prevent unpredictable behavior.

## isHit()
Return `True` when the vehicle collides with something.

> **Returns** <br/>
> boolean

## resetLocation()
Reset the vehicle to the default spawn point in a map.
The spawn point can be set by `setLocation(x, y, z)`.

> **Returns** <br/>
> void

## getLocation()
Get vehicle's current location.

> **Returns** <br/>
> list of float: [x, y, z]

## setLocation(*float x*, *float y*, *float z*)
Set vehicle's location.

> **Parameters** <br/>
> `x, y, z`: target location (in centimeter) <br/>

> **Returns** <br/>
> void

## getRotation()
Get vehicle's current direction.

> **Returns** <br/>
> list of float: [roll, yaw, pitch]

## moveByDistance( *float dx*, *float dy*, *float dz* )
Move vehicle by specific distance. Return `True` when success.

> **Parameters** <br/>
> `dx, dy, dz`: distance to move along each axes (in centimeter) <br/>

> **Returns** <br/>
> boolean

## turnByDegree( *float degree* )
Turn vehicle by degree on yaw axis. Return `True` when success.

> **Parameters** <br/>
> `degree`: positive for clockwise rotation <br/>

> **Returns** <br/>
> boolean

## createMapObject( *int obj_type*, *float x*, *float y*, *float z* )
Spawn an object at specific location. Return `True` when success.

> **Parameters** <br/>
> `obj_type`:   **-1**: fire, **0**: chair, **1**: table, **2**: bookshelf, **3**: door, **4**: stair <br/>
> `x, y, z`: target location (in centimeter) <br/>

> **Returns** <br/>
> boolean

## simGetImages( *ImageRequest img_request_list* )
Camera control. 

> **Returns** <br/> 
> list of compressed png byte array

## loadMap(int map_id)
Return `True` when the map can be reloaded. <br/>

**Note:** The client will be disconnected and need to reconnect back after the new map is reloaded.

> **Parameters** <br/>
> `map_id`:  the index of the list obtained by `getMapNames()` <br/>

> **Returns** <br/>
> boolean

## getMapNames()
Return **['map_0', 'map_1', ...]**, the list of map names

> **Returns** <br/>
> list of string