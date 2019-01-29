# **THIS PAGE IS UNDER CONSTRUCTION**

For communicating with the robot, we need a standard set of instructions. These will be sent to the robot via the server in a JSON file. 

Below are a list of commands that will be sent to the robot and what the execution should be:
# Definitions

**forwards**/**front**: the direction in which the grabber extends 

# Format

Each job will contain the following

| Tag             | Description                                                      |
|-----------------|------------------------------------------------------------------|
| id              | The server ID of the job                                         |
| start           | The position at which the robot is currently                     |
| finish          | The position at which the robot should finish the job            |
| end_state       | The state which the robot should assume once finished            |
| instruction_set | A array of instruction which the robot should complete in order  |

### Example Job
```json
{
   "id":"1234",
   "start":{
      "x":0,
      "y":0
   },
   "finish":{
      "x":0,
      "y":1
   },
   "end_state":"unload",
   "instruction_set":[
      {
         "instruction":{
            "command":"move",
            "parameters":{
               "blocks":1,
               "direction":"forward"
            }
         }
      }
   ]
}
```
# Commands
## move
### Description

This command moves the wheel base of the robot a set number of blocks in a set direction.

### Parameters

_blocks_:
the number of blocks in the grid the robot should move. Always greater than 0.

_direction_: the direction to move relative to the front of the robot. Always one of the following: 
 * `forward`   
 * `back`      
 * `left`      
 * `right`     

### Example Instruction 

**Input**
```json
{
   "instruction":{
      "move":"grab",
      "parameters":{
         "blocks":3,
         "direction":"forward"
      }
   }
}
```
**Expected Action**

The robot moves 3 blocks forwards

## lift

### Description

Raises and lowers the lift

### Parameters

_height_ -> the height at which the robot should raise its lift to. 0 is the bottom shelf. 

### Example Instruction

**Input**

```json
 {
   "instruction":{
      "command":"lift",
      "parameters":{
         "height":2
      }
   }
}
```

**Expected Action**

The robot moves it's lift to be in line with the second

## grab

### Description

The robot extends its grabbing mechanism and loads the item on the current shelf.

### Example Instruction

```json
{
   "instruction":{
      "command":"grab",
      "parameters":{}
   }
}
```

