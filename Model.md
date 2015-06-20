### Model
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*controls the state of controllers as well as manipulate the current ones*

This module handles the application states of the pygame framework. Functionality includes loading/playing/pausing controllers and permanent controllers. Only a single controller can run at a time, but multiple permanent controllers can be running at the same time in the background. The purpose of having only one controller at a time forces smoother handling of switching between screens.
* Model
* NoSuchControllerException

#### Model
```*(event_manager) -> Model*```  

| Function    | Description  |
| :---------- | :----------- |
| ```add_controller```           | adds a controller  |  
| ```remove_controller```        | removes a controller  |
| ```add_perm_controller```      | adds a permanent controller  |
| ```remove_perm_controller```   | removes a permanent controller  |
| ```pause_current_controller``` | pauses the current controller  |
| ```pause_perm_controller```    | pauses a permanent controller  |
| ```pause_all```                | pauses all controllers running  |
| ```load```                     | load a controller and pause the current one  |
| ```load_perm```                | loads a permanent controller  |
| ```notify```                   | event handler |

The ```Model``` class effectively controls the listeners to the pygame running state. Permanent controllers should be used for singletons that may be influential throughout the whole program, while regular controllers should be added for anything that would be a "short instance." This typically includes menus and gameplay.

**add_controller**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*adds a controller*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*add_controller(name, controller) -> None*  
Paragraph description of what this function does. What do the parameters alter. Anything tricky to watch out for. Recommended usages if any. 

**remove_controller**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*brief description of function*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*remove_controller(name, controller) -> None*  
Paragraph description of what this function does. What do the parameters alter. Anything tricky to watch out for. Recommended usages if any. 

**add_perm_controller**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*brief description of function*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*add_perm_controller(name, controller) -> None*  
Paragraph description of what this function does. What do the parameters alter. Anything tricky to watch out for. Recommended usages if any. 

**remove_perm_controller**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*brief description of function*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*remove_perm_controller(name, controller) -> None*  
Paragraph description of what this function does. What do the parameters alter. Anything tricky to watch out for. Recommended usages if any. 

**pause_current_controller**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*brief description of function*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*pause_current_controller(None) -> None*  
Paragraph description of what this function does. What do the parameters alter. Anything tricky to watch out for. Recommended usages if any. 

**pause_perm_controller**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*brief description of function*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*pause_perm_controller(name) -> None*  
Paragraph description of what this function does. What do the parameters alter. Anything tricky to watch out for. Recommended usages if any. 

**pause_all**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*brief description of function*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*pause_all(None) -> None*  
Paragraph description of what this function does. What do the parameters alter. Anything tricky to watch out for. Recommended usages if any. 

**load**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*brief description of function*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*load(name, controller=None, delete_current=False) -> None*  
Paragraph description of what this function does. What do the parameters alter. Anything tricky to watch out for. Recommended usages if any. 

**notify**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*event handler*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*notify(event) -> None*  
Paragraph description of what this function does. What do the parameters alter. Anything tricky to watch out for. Recommended usages if any. 