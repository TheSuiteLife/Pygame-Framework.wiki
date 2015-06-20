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
The functions that are added to the render list must only accept a "tick time" parameter, which is the time since the last frame update.

**remove_from_render**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*removes a rendering function from the ```render_list```  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*remove_from_render(func, weight) -> None*  
Note that the weight must match the weight of the function when it was originally added to the render list.

**add_perm_controller**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*adds a controller to the ```perm_controllers``` dictionary*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*add_perm_controller(func, weight) -> None*  

**print_functions**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*prints all the rendering functions and their weights in order*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*print_functions(None) -> None*  
Useful for debugging.

**update_resolution**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*resizes the resolution of the window*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*update_resolution(None) -> None*  
When calling this method, make sure to resize everything else. This could be done by adding a new ```WindowResize``` event.

**render**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*invokes the rendering functions in ```render_list``` in order*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*render(tick_time) -> None*  
Lower weight functions get rendered first while higher weighted functions get rendered last. Typically, backgrounds will have a weight of 0, normal gameplay will have a weight of 10, and final screen effects will have a weight of 20. The time since the last frame will be passed in to every function.

**pause_all**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*pauses all currently running controllers*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*pause_all(None) -> None*  
Invokes all currently running controllers' ```pause``` method. 

**notify**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*event handler*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*notify(event) -> None*  
For every ```TickEvent```, the render function will be called while passing in the time since the last frame. 