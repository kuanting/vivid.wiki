In this tutorial we will show you how to use VIVID Python API to control your drone. <br/>
Suppose you have selected a scene and Vivid Drone as your vehicle:

<p align="center">
  <img width="460" src="https://github.com/kuanting/vivid/blob/master/images/drone_in_office.png">
</p>

Let's do a random fly first. First make sure you have Python installed in your environment. 

``` bash
$ git clone https://github.com/kuanting/vivid.git
$ cd deep_learning/
$ pip install msgpack-rpc-python   ### install Python RPC library
$ python random_fly.py
```

The drone will start to fly frenziedly.
<p align="center">
  <img src="https://github.com/kuanting/vivid/blob/master/images/random_fly_in_office.gif">
</p>

The source code of `random_fly.py` is listed below. First we use `VividClient` to connect to our environment:
`client = VividClient(ip="127.0.0.1", port=16612)`

Then we use `moveByDistance()` fly our drone, `isHit()` to check if the drone has hit a obstacle, and `turnByDegree()` to make random turns when we hit a obstacle.

```python
from VividClient import *
import random
import time

speed = 50
turnSpeed = 5 

# Connect to a VIVID environment through TCP/IP
client = VividClient(ip="127.0.0.1", port=16612)

while True:
    # Move forward
    client.moveByDistance(speed, 0, 0)

    # Check if we hit an obstacle
    collision = client.isHit()

    if collision == True:
        # Collision! Change direction randomly from degree -270, -180, -90, 90, 180, 270
        rand_degree = (round(random.random()*10) % 7 - 3)*90
        print("Collision! Turn randomly by degree " + str(rand_degree))
        
        # Turn smoothly at turnSpeed for visual effect. 
        # This part can be replaced by simply calling client.turnByDegree(rand_degree)
        deg = 0
        while deg < abs(rand_degree):
            if rand_degree > 0:
                client.turnByDegree(turnSpeed)
            else:
                client.turnByDegree(-turnSpeed)
            deg = deg + turnSpeed
```
