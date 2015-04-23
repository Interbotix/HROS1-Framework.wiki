rme (robot motion editor) is a customized version of the original Darwin-OP 'action_editor'

### RME Getting Started

Your robot should be in a sitting position prior to launching RME. 
Always support/spot the robot while launching RME, playing an animation, or toggling servo torque. 

### RME Command List
* **exit**               Exits the program.
* **re**                 Refreshes the screen.
* **b**                  Move to previous page.
* **n**                  Move to next page.
* **page [index]**       Move to page [index].
* **list**               View list of pages.
* **new**                Clears data of current page and initializes page.
* **copy [index]**       Copy data from page [index].
* **set [value]**        Sets value on cursor [value].
* **save**               Saves changes.
* **play**               Motion playback of current page.
* **g [index]**          Motion playback of STP[index].
* **name**               Name for current page or changes the name of current page.
* **time**               Change time base playing.
* **speed**              Change speed base playing.
* **w [index]**          Overwrites data from STP[index] with STP7.
* **i**                  Inserts data from STP7 to STP0. Moves data from STP[x] to STP[x+1].
* **i [index]**          Inserts data from STP7 to STP[index]. Moves data from STP[index] to STP[index+1].
* **m [index] [index2]** Moves data from [index] to [index2] step.
* **d [index]**          Deletes data from STP[index]. Pushes data from STP[index] to STP[index-1].
* **on/off**             Turn On/Off torque from ALL actuators.
* **on/off [index1] [index2] ...**  
*        **[index1]-[index2] ...**  from one index to another
*        **ra la rl ll h ...** right arm, left arm, right leg, left leg, head

### Additional Documentation and Reference
[Robotis documentation on action_editor](http://support.robotis.com/en/product/darwin-op/development/tools/action_editor.htm)