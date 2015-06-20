### View
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*Renders application state to the screen*

The View module handles how the screen will be rendered. This is done by having a list of functions that will be called in order to blit to the main screen. 

#### View
*```(event_manager) -> View```*  

| Function    | Description  |
| :---------- | :----------- |
| ```add_to_render```           | adds a rendering function  |  
| ```remove_from_render```      | removes a rendering function  |
| ```print_functions```         | lists the rendering functions  |
| ```update_resolution```       | changes the resolution  |
| ```render```                  | render a frame  |
| ```notify```                  | event handler  |

**add_to_render**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*adds a rendering function to the ```render_list``` based off its weight*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*add_to_render(func, weight) -> None*  

**remove_from_render**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*removes a controller from the ```controllers``` dictionary*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*remove_from_render(func, weight) -> None*  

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