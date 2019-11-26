The Python API consists of the following files that each will be explained here.
```
client
     |
     |- player.py (The Main player file that you should fill)                     ** You Should Change This **
     |- sample.py (The Sample player file that filled for you)                    ** Don't Change **
     |- client.py (The main python application that should run)                   ** Don't Change **
     |- simplus.proto (Protobuf Message shows what you receive and what you send) ** Don't Change **
     |- simplus_pb2.py (Auto-generated file from the protobuf library)            ** Don't Change **
     |- simplus_pb2_grpc.py (Auto-generated file from the grpc library)           ** Don't Change **
     |_ requirements.txt (list of requirements for python client application)     ** Don't Change **
```
Please first look at [messages](Messages).
## Player:
This file consists of three functions:
1. **Start** (Called at the beginning of the Game)

You Received **world info** from the first argument and should fill your **team info** in the next one.
```python
def Start(world_info, team_info):
    """ THIS FUNCTION WILL BE CALLED IN THE BEGINING
        world_info : IN  {team_count, robot_per_team, color_sensors, distance_sensors, check_points}
        team_info  : OUT {name}
    """
    global info
    info = world_info
    # Fill your team information
    team_info.name = 'my_team_name'
```

2. **Play** (Called every loop of the simulator)

You Received **robot observation** and **server info** then you should fill your **robot command** in the next one.
The **id** shows the ID of your robot in case you have more than one robot in the world.

```python
def Play(id, server, observation, command):
    """ THIS FUNCTION WILL BE CALLED FOR EACH ROBOT
        id         : IN robot ID
        server     : IN server Infomation {time, score, state}
        observation: IN {camera, position, color[], distance[]}
        command    : OUT {linear, angular, LED, actions[]}
    """
    # Your will be here
```

3. **End** (Called at the end of the Game)

You Received **server info** from the first argument and should fill your **result** in the next one.

```python
def End(server, result):
    """ THIS FUNCTION WILL BE CALLED AT THE END
        server : IN server Infomation {time, score, state}
        result : OUT {message, map}
    """
    # Get ending server info from server

    # Fill your final result here
    result.message = 'The Ending Message'
```

