## Background

The game runs a scenario from the various data resources as described in [the task data documentation](https://stgit.dcs.gla.ac.uk/team-project-h/2024/sh07/sh07-main/-/wikis/Documentation/Technical-Documentation/Task-Data). Within Godot these data resources can be quite cumbersome to edit as a single file must be created for each resource, and edited in a small window, it can also be difficult to see how the data fits together.

The task editor aims to fix most of these issues by offering a visual graph node editor that can be used to design scenarios. This editor is not aimed at users but is instead a development tool used to develop scenarios for the game, and requires some understanding of the implementation to use effectively. The tool could be developed further to be simplified for users to be able to use, but that is not the current goal of the tool.

This documentation aims to give enough information for someone to be able to use the system. There will be further documentation for the technical implementation of the system.

## How to Use

#### Loading a scenario.
- First load up the scene Scenes/Editor/task_editor.tscn
- Then select the GraphEdit node in the scene tree
- In the inspector, there will be a field called Scenario to Edit, change this resource to the scenario you want to edit.
![image](uploads/63afd69b23d249d061f6cdd7d433f6f7/image.png){height=400px}
- Press F6 or this button in the top right: ![image](uploads/97d238cec873265d33684425df4b14ff/image.png).
- Now you may edit the scenario.

#### Saving a scenario
- To save a scenario press the save button at the top.
- Shortcut keys do NOT save the scenario.
- The scenario does not automatically save, so save often and regularly. 
- Saving also saves the current layout of the nodes, this is further explained in the limitations section.

#### Adding a node
- There are two ways of creating nodes. 
- You can either use any of the buttons at the top, labelled New Task etc
- Or you may drag from an empty connector and the editor will create a new node of the implied type as shown below:
![image](uploads/beb2b4e50f85e3139febe7bd6d6bb256/image.png)

###### IMPORTANT NOTES
- Creating a sender gives the user an option to pick from senders that already exist. This feature exists to allow messages to have the same sender without there being a ton of overlapping connections.
- Do NOT create a task node from dragging from a prerequisite node, a visual connection is made but does not actually exist, and can cause bugs later down the road. Saving and reopening the scenario will show that this connection does not actually exist. The presence of this issue is further described in the limitations section.
- Creating a message node from a prerequisite node will not create an automatic connection, this is intended as it there are two possible options it could connect to: antirequisites or prerequisites.

#### Deleting a node
- Nodes can be deleted in two ways
- You may either press the X button on the node itself
- Or you can select a node, or multiple nodes, and press the delete button on your keyboard.

#### Editing a node
- The fields of nodes can be edited freely.
- If a field of a node turns red, that means the data is invalid and when saved a default value will be used instead.
- The meaning of the node fields and their values are explained in the [task data documentation.](https://stgit.dcs.gla.ac.uk/team-project-h/2024/sh07/sh07-main/-/wikis/Documentation/Technical-Documentation/Task-Data)

###### IMPORTANT NOTES
- Be aware that these values are not updated in the scenario until the save button is pressed. 
- Ensure that there are no duplicate task IDs.
- Editing one instance of a sender will automatically update all related senders. 

#### Connecting Nodes
- To the left or right of every node you can see small coloured circles. These are where connections are made.
- Connections can only be made between a left side and a right side (or a right side and a left side), and between two connections of the same color.
- Click and drag on a connection to begin creating a new connection, release once you have reached the node you want to connect to.

###### IMPORTANT NOTES
- Occasionally you may miss when you release click and this will on most occasions create a new node in the middle of the screen, this new node can easily be deleted and you may try to make the connection again.
- If a connection is not being created once the drag is finished, this means it is not a valid connection.
- Do NOT connect a task node to a prerequisite until the task ID is inputted and do NOT change the task ID once a connection has been made as this will break the connection. This is explained further in the limitations section.
- Connect the response nodes to the message nodes in the order you want them to appear in the message response page. For example if you want a particular response to appear last for a specific message, make sure to connect that response node last to that specific message node.
- If you want to check for "ghost" connections, save the scenario, close the program and load it up again, any connections that appeared connected but were not actually connected, will no longer be connected.

## Implementation

The system is implemented using Godot's built-in [GraphEdit](https://docs.godotengine.org/en/stable/classes/class_graphedit.html) system.

#### Nodes
Each node has it's own script e.g Message has a MessageGraphNode script, these all extend from TaskEditorGraphNode which further extends from [GraphNode](https://docs.godotengine.org/en/stable/classes/class_graphnode.html)

Each node creates fields upon being instantiated which connects that field being edited to a callback function which then updates the underlying resource. Below is an example of the message_text field in MessageGraphNode being created.
![image](uploads/c0ac7379c63b3cdbd8e4b8f02466cfe1/image.png)

Each GraphNode also has an InPortNums enum and an OutPortNums enum. These state the port number of a specific connection a node can make. Below is an example of this in the MessageGraphNode.
![image](uploads/ecbe57e9d57d26399b02beea669ce946/image.png)

Each node also has an overridden implementation of four functions in TaskEditorGraphNode. These are
- assign_connection, which takes in a connection trying to be made, makes that connection if its valid and returns true, or returns false if it is not.
- remove_connection, same as above except for removing a connection.
- create_node_to_connect_from_empty, returns the node type when a node is created from dragging into an empty space from the left hand side of a node. Returns null if there is nothing to be done.
- create_node_to_connect_to_empty, same as above except for the right hand side of the node.

#### TaskGraphEditor
This script extends from the Godot GraphEdit. 

This is where all the nodes are controlled, and scenarios are saved and loaded. 

Saving is done in two steps:
- First the Scenario resource is saved, including all the updated information.
- Second, an EditorSave resource is either updated or created, depending if there is already and EditorSave for that scenario

Loading can be done in either two ways:
 - From an EditorSave file
 - From a scenario file, the nodes will be slightly sorted but there is no good sort algorithm, explained further in the limitations section.

#### EditorSave
Stores a related Scenario and a dictionary where the key is a resource such as Message, and the value is a position.

Also stores a dictionary of all connections, excluding task to prerequisite as these are discovered when a scenario is loaded.

## Limitations / Known Issues

The system is using an experimental API which could be changed in any update of Godot, this system should be moved to a more permanent system. 

The save system saves meta data about the editor state such as node position as there is no good graph node sorting algorithm, some were explored during development but is a problem that remains unsolved even in more mature node-based editors such as Blender and Unreal Engines Blueprints. From this it was decided that attempting to sort the nodes upon loading a scenario was way out of scope for the program, and that metadata about the current layout of the editor must be saved instead, so that the users layout of nodes is used rather than an algorithmically generated layout.

Changing a task ID breaks the connection between the task and the prerequisite. This is also why it is not recommended to create a task node by dragging from a prerequisite node, as the task node is created with an empty id, which is then changed and then breaks the connection.

There is no check to see if there is a duplicate task ID, a duplicate task ID could cause unexpected behaviour in the scenario.

Creating a sender by dragging does not create a connection, this is because it goes through a different system than every other node and the implementation would have to be changed greatly to make it connect automatically. While doable, is out of scope for the current implementation.

