In this tutorial we will show you how to select characters, scenes, and use VIVID API to perform deep reinforcement learning.

First, download the latest binary file from [here](https://github.com/kuanting/vivid/tree/master/binaries), run the executable file `VIVID.exe`.

VIVID supports four characters: AirSim Drone, Vivid Drone, Vivid Robot and AirSim Car. 
![Four Characters](https://github.com/kuanting/vivid/blob/master/images/four_characters.png)

The default character is Vivid Drone, which supports AirSim functions as well as additional APIs for deep reinforcement learning. The flight behavior is simplified. The manual controls are listed below:

| Key | Function |
|---------|-----|
|Esc | Vivid Menu |
|W S A D <br/> ↑ ↓ ← → | Fly in X-Y plane |  
|Space / Ctrl |Fly Up / Down  |
|Q / E				|(Left / Right ) yaw rotation |  
|Alt + P			| Take screenshot |


Press `Esc`, the Vivid menu will appear:
![VIVID Main Menu](https://github.com/kuanting/vivid/blob/master/images/vivid_menu.png)

The default port of Vivid Drone is 16612. The port can be configured in `Config/settings.json`. Unlike AirSim, the setting file is saved at local folder. To change API port, one need toadd the following paragraph in the JSON file
``
"VividDrone": {
   "ApiServerPort": 16600
}
``

VIVID provides additional API for deep reinforcement learning:

| | API Function | | Description |
|-|--------------|-|-------------|
| bool | isHit | | |
| void | resetLocation  | | |
| void | setLocation | (float x, float y, float z) | |
| bool | moveByDistance | (float dx, float dy, float dz) |  |
| bool | turnByDegree | (float degree)   |  |  
| bool | createMapObject | (int obj_type, float x, float y, float z) |  |
