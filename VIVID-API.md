|**API Name**      | **Description** |
|----------------|-------------|
| isHit()          | Return **True** when the vehicle hits something |
| resetLocation()  | Reset vehicle to the default spawn location in a map. |
| getLocation()    | Get vehicle's current location.|
| getRotation()    | Get vehicle's current direction.|
| moveByDistance( **float** dx, **float** dy, **float** dz )| Move vehicle by specific distance (in centimeter) |
| turnByDegree( **float** degree )| Turn vehicle by degree on Yaw axis |  
| createMapObject( **int** obj_id, **float** x, **float** y, **float** z ) | Spawn an object at specific location.|
| simGetImages( **ImageRequest** img_request_list )| Camera control. Return list of compressed png byte array.|

### isHit()
### resetLocation()
### getLocation()
### getRotation()
### moveByDistance( *float dx*, *float dy*, *float dz* )
### turnByDegree( *float degree* )
### createMapObject( *int obj_id*, *float x*, *float y*, *float z* )
### simGetImages( *ImageRequest img_request_list* )