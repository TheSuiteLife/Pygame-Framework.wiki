### Model
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*controls the state of controllers as well as manipulate the current ones*

This module handles the application states of the pygame framework. Functionality includes loading/playing/pausing controllers and permanent controllers. Only a single controller can run at a time, but multiple permanent controllers can be running at the same time in the background. The purpose of having only one controller at a time forces smoother handling of switching between screens.
* Model

#### Model
*```(event_manager) -> Model```*  

| Function    | Description  |
| :---------- | :----------- |
| ```add_controller```           | adds a controller  |  
| ```remove_controller```        | removes a controller  |
| ```add_perm_controller```      | adds a permanent controller  |
| ```remove_perm_controller```   | removes a permanent controller  |
| ```pause_current_controller``` | pauses the current controller  |
| ```pause_perm_controller```    | pauses a permanent controller  |
| ```pause_all```                | pauses all currently running controllers  |
| ```load```                     | load a controller and pause the current one  |
| ```load_perm```                | loads a permanent controller  |
| ```notify```                   | event handler |

The ```Model``` class 

**add_controller**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*adds a controller to the ```controllers``` dictionary*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*add_controller(name, controller) -> None*  

**remove_controller**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*removes a controller from the ```controllers``` dictionary*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*remove_controller(name, controller) -> None*  

**add_perm_controller**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*adds a controller to the ```perm_controllers``` dictionary*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*add_perm_controller(name, controller) -> None*  

**remove_perm_controller**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*removes a controller from the ```perm_controllers``` dictionary*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*remove_perm_controller(name, controller) -> None*  

**pause_current_controller**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*pauses the current controller*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*pause_current_controller(None) -> None*  
Invokes the current controller's ```pause``` method.

**pause_perm_controller**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*pauses a specified permanent controller*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*pause_perm_controller(name) -> None*  
Attempts to invoke the specified permanent controller's ```pause``` method.

**pause_all**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*pauses all currently running controllers*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*pause_all(None) -> None*  
Invokes all currently running controllers' ```pause``` method. 

**load**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*loads a controller*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*load(name, controller=None, delete_current=False) -> None*  
If a controller is not specified, it will attempt to find the controller in the ```controllers``` dictionary and invoke that controller's ```run``` method. Similarly, if a controller is passed in, it will add the controller to the dictionary and run it.  Loading a controller will cause the current controller to pause. The optional ```delete_current``` parameter decides whether the current controller should be deleted (removed from the ```controllers``` dictionary).

**load_perm**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*loads a permanent controller*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*load_perm(name, controller=None) -> None*  
If a controller is not specified, it will attempt to find the controller in the ```controllers``` dictionary and invoke that controller's ```run``` method. Similarly, if a controller is passed in, it will add the controller to the dictionary and run it.  

**notify**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*event handler*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*notify(event) -> None*  
This handles events, namely the ```QuitEvent```. It will cause all controllers and permanent controllers to run their ```remove``` methods. 