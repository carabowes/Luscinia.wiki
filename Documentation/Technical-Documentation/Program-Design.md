![ProgramDesign](uploads/61f446f494250490d4ff1e568496babc/ProgramDesign.png)

There are two singletons within the design of the program, Game Manager and UI Event Bus. Game Manager oversees all things related to the game and acts as a gateway between the game, its data managers and the UI controllers. The UI event bus is only for global UI events that the UI can react to, none of the game managers will react to the UI event bus. 

The Game Manager singleton will have a series of signals that other managers and UI controllers can connect to, below is a list of such signals. This is Godots version of the Observer pattern.

**Task Signals**

`task_started (task_instance : TaskInstance) `

`task_finished (task_instance : TaskInstance) `

`task_updated (task_instance : TaskInstance) `

**Message Signals**

`message_sent (message_instance : MessageInstance) `

`message_responded (response : Response, message_instance : MessageInstance) `

`message_read (message_instance : MessageInstance) `

**Time Signals** 

`turn_progressed (new_turn : int) `

**Resource Signals**

`resource_gained (resource_name : String, gain_amount : int) `

`resource_lost (resource_name : String, loss_amount : int)` 

`resources_updated ()`
 
**Game Signals**

`game_started (scenario : Scenario) `

`game_finished (scenario : Scenario) `

`game_paused () `

`game_restarted (scenario : Scenario) `

`game_exited () `

These signals can easily be extended to add more if needed, and not all are fully implemented into the implementation as they were not needed, but would be fairly trivial to set up.

The Game Manager also contains a couple of methods in regards to the control of the game, like `start_game(scenario)`, `pause_game()` and `restart_game()`. These can be called from any script at any time.

The UI event bus has a less concrete definition of signals as it flexible to that current implementation of UI, but for example such a signal could be message_navbar_button_pressed(). 

Godot runs on a tree like structure of nodes, where each node is an element in the game, whether this is UI or a data manager. It is good practice and advisable that there is little to zero coupling from child to parent, however coupling is allowed from parent to child. The idea here is that each element can be reused with different parents without having to be rewritten. The coupling from parent to child is unavoidable as data needs to be sent downwards to the child, so a reference is needed.  

The UI manager will take the data managers and pass down references to these managers to the elements that need a reference to it. For example at the start of the game, the UI manager will pass a reference to the Game Timer to the UI timer, this decreases coupling between single UI elements and the rest of the game.

**Motivation**

The motivation for this is to improve modularity and reduce coupling, having a concrete API definition for Game allows for a common understanding of how the game, data and UI should communicate. This allows for new UI’s to be constructed and changed without changing any of the game data processing. The opposite is also true where how the data is processed can be changed and the UI will be respondent to this change.  