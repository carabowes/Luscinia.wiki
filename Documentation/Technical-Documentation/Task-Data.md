## Contents
- Data Layout
    - Message
    - Message Instance
    - Response
    - Sender
    - Task Data
    - Task Instance
    - Event Effect
    - Effect
    - Prerequisite
- Relationship Diagram
- Example Data

## Data Layout

Below is how task data will be stored. All data will be stored in the Godot Engine using Godot resources.
All data will be generated before the game is run, except for Task Instance data which will be generated at runtime.

There still needs to be some consideration for adding relationships to the prerequisites.


### Message
| Data            | Data Type           |
|-----------------|---------------------|
| Message         | String              |
| Reponses        | Array[Response]     |
| Default Response Index | Int          |
| Sender          | Sender              |
| Prerequisites   | Array[Prerequisite] |
| Antirequisites  | Array[Prerequisite] |
| Turns to Answer | Int                 |
| Is Repeatable   | Boolean             |
| Cancel Behaviour| Enum                |

**Message**: The message that is being sent to the player. To split message across multiple text bubbles use the delimeter "\\".

**Responses**: The array of responses that the player can give to a message. Each response will correspond to a certain task starting.

**Default Response Index**: The index corresponding to the response in the responses array that is picked automatically as the player response if they do not answer the message in time. A value of -1 (or any value that is not within range of the array of responses) means that no response will be picked.

**Sender**: The person who is sending the message, e.g the government.

**Prerequisuites**: The list of conditions that need to be true for the message to be sent. If any one condition is true at the start of a turn and the message is not currently sent, the message is sent.

**Antirequisites**: The list of conditions that stop a message from being sent. If any one condition is true at the start of a turn then then message will not be sent.

**Turns to Answer**: Maximum number of turns the player will have to reply to a message. -1 means they can take as long as they want to reply to the message.

**Is Repeatable**: If the message has been sent and replied to already, can it be sent again?

**Cancel Behaviour**: The behaviour that is undertaken when a task is cancelled, there can be 5 values: NOTHING, FORCE_RESEND, PREREQ_RESEND, ACT_AS_COMPLETED and PICK_DEFAULT.
- NOTHING: No specific behaviour is undertaken when the task is cancelled.
- FORCE_RESEND: When the task is cancelled the message is sent again on the next turn no matter what prerequisites it originally needed.
- PREREQ_RESEND: When the task is cancelled, the message is placed back into the pool and will be sent once its prerequisites are met again.
- ACT_AS_COMPLETED: When cancelled the game still acts as if the task was completed (does not give the gained resources or full relationship, only adds the task_id to completed task)
- PICK_DEFAULT: Acts as if the default option in the message was completed rather than the task that was initially started.

 
### Message Instance

| Data          | Data Type |
|---------------|-----------|
| Message Status | Enum      |
| Message       | Message   |
| Turns Remaining| Int       |
| Player Response| String    |

**Message Status**: Can either be UNREAD, READ, or REPLIED.

**Message**: The message that is related to the message instance.

**Turns Remaining**: The turns remaining to answer the message before it can't be answered anymore or a default response is picked.

**Player Response**: Starts off empty, when a player responds to the message this value is set to the response.

### Response
| Data          | Data Type |
|---------------|-----------|
| Reponse Name  | String    |
| Response Text | String    |
| Relationship Change | Float |
| Task          | TaskData  |

**Response Name**: What will be shown to the player when they are selecting a response option, i.e. : Send a large team, Send a small team, Don't send a team

**Response Text**: The text of the response by the player.

**Relationship Change**: How the players relationship changes when accepting this task.

**Task**: The data of the task that that specific response will begin. This can be used to show what resources the response will incur etc.


### Sender
| Data         | Data Type |
|--------------|-----------|
| Name         | String    |
| Image        | Image     |
| Relationship | Float     |
| UsesRelationship | Bool  |

**Name**: Name of the sender e.g The Government

**Image**: Image that will show on the sender, think iMessage/Whatsapp profile picture

**Relationship**: Negative numbers represent a bad relationship, positive numbers represent a good relationship.

**UsesRelationship**: Not all senders will have a relationship, such as UN OCHA Agent - NOT IMPLEMENTED


### Task Data
| Data                     | Data Type                 |
|--------------------------|---------------------------|
| TaskID                   | String                    |
| Name                     | String                    |
| Icon                     | Texture2D                 |
| Start Location           | Vector2                   |
| Resources Required       | Dictionary {String : Int} |
| Resources Gained         | Dictionary {String : Int} |
| Expected Completion Time | Int                       |
| Effects of Random Events | Array[EventEffect]        |

**Task ID**: A unique string that corresponds to the task. E.g. could be something like AID01 for the first aid task.

**Name**: Display name of the task that the user will see. E.g. Providing aid in Koza

**Icon**: Texture2D of icon of task.

**Start Location**: Corresponds to a pixel location on the map for the task to be.

**Resources Required**: Dictionary that shows how much of a specific resource is required for a task.

**Resources Gained**: Dictionary that shows how much of a specific resource is gained on task completion.

**Expected Completion Time**: Recorded in hours, expected time that the task will take to complete in, (events may add time to task).

**Effects of Random Events**: Array of effects that will happen to a task when a specific event happens. 


### Task Instance Data
| Data             | Data Type                 |
|------------------|---------------------------|
| TaskData         | Resource                  
| Current Progress | Int                       |
| Extra Time       | Int                       |
| Current Location | Vector 2                  |
| Is Completed     | Boolean                   |
| Actual Resources | Dictionary {String : Int} |

Task Instance is the actual instance of task that is running in the game world. 

**TaskData**: Actual data of the task.

**Current Progress**: How much time has been spent on the task. Measured in whole hours.

**Extra Time**: How much time has been added on to the current task, could be due to an event or other reasons.

**Current Location**: Refers to a pixel location on the map of the current location of the task.

**Is Completed**: Whether the task has been finished or not.

**Actual Resources**: Sometimes resources will be lost during a task, this keeps track of the current resources left in the task.


### Event Effect
| Data    | Data Type     |
|---------|---------------|
| Event   | String        |
| Effects | Array[Effect] |

**Event**: The event that has taken place. E.g "Aftershock", "Rainfall", "Car break down"

**Effects**: The effects that have a chane of happening to a task because of that event.


### Effect
| Data               | Data Type   |
|--------------------|-------------|
| Effect Type        | Enum        |
| Resource           | String      |
| Change In Resource | Int         |
| Chance             | Float [0,1] |

**Effect Type**: There are 3 types of effects, RESOURCE, TIME, FAILURE. 

RESOURCE is a change in resources.
TIME is a change in time.
FAILURE is complete task failure.

They have an order of importance and will be executed in the order of RESOURCE > TIME > FAILURE. This is to allow any effects that remove resources to take place before the task fails due to a failure effect.

**Resource**: If the effect type is RESOURCE, this decides what resource is being affected.

**Change in Resource**: How much the resource/time will be impacted by the event. Negative numbers to remove time/resources, positive numbers to add time/resources.

**Chance**: Chance that the effect takes place when a corresponding event happens. 1 corresponds to a 100% chance, 0 to an 0% chance.


### Prerequisite
| Data   | Data Type     |
|--------|---------------|
| TaskID | Array[String] |
| Chance | Float [0,1]   |
| Events | Array[String] |
| Min Turn| Integer       |
| Max Turn| Integer       |

All conditions inside a prerequisite must be true for the prerequisite to be true. They will be validated at the start of every turn.

**TaskID**: An array of strings that corresponds to tasks that must be completed before the prerequisite is true. All tasks inside array must be completed.

**Chance**: Chance of the prerequisite being true. 1 is 100%. 0 is 0%.

**Events**: An array of strings that corresponds to events that must have taken place before the prerequisite is true. All events inside array must have taken place.

**Min Turn**: The minimum turn that this prerequisite can happen.

**Max Turn**: The maximum turn that this prerequisite can happen.


## Relationship Diagram
![task-data-relationships.drawio.svg](uploads/c3a737a03d7816ff72c4bf1369fcabfa/task-data-relationships.drawio.svg)


## Example Data

TODO
