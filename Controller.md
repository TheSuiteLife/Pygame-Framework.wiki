### Controller
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*handles mouse and keyboard input*

These controllers holds sets of functions that will be called on when a specific key or mouse button is pressed. Actions happen on key down as well as key up, which is the same thing with mouse presses. Functions will be called on an event basis in the pygame infrastructure. Since these functions are held in sets, their order cannot be guaranteed. Additionally, a copy is made through the iteration, thus having a function remove another one will still call the other function.

* KeyboardController
* MouseController
* InputController

#### KeyboardController
*```(None) -> KeyboardController  ```*

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*holds the different keyboard functions*

This class only holds two sets: one for key-up and the other for key-down. Set elements are tuples that consist of the pygame key and the function to be called on.

#### MouseController
*```(None) -> MouseController  ```*

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*holds the different mouse functions*

There are nine separate sets to hold mouse functions. Left down, left up, middle down, middle up, right down, right up, scroll down, scroll up, and mouse move. The elements of these sets are functions. 

#### InputController
*```(event_manager) -> InputController  ```*

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*generalized input handler*

| Function    | Description  |
| :---------- | :----------- |
| ```add_key_down```    | adds a key down function     |  
| ```rem_key_down```    | removes a key down function  |
| ```add_key_up```      | adds a key up function       |  
| ```rem_key_up```      | removes a key up function    |
| ```add_mouse_move```  | adds a function for when the mouse moves  |
| ```rem_mouse_move```  | removes a function for when the mouse moves  |
| ```add_ml_down```     | adds a function for when the mouse left clicks down  |
| ```rem_ml_down```     | removes a function for when the mouse left clicks down  |
| ```add_mm_down```     | adds a function for when the mouse middle clicks down  |
| ```rem_mm_down```     | removes a function for when the mouse middle clicks down  |
| ```add_mr_down```     | adds a function for when the mouse right clicks down  |
| ```rem_mr_down```     | removes a function for when the mouse right clicks down  |
| ```add_ml_up```       | adds a function for when the mouse left clicks up  |
| ```rem_ml_up```       | removes a function for when the mouse left clicks up  |
| ```add_mm_up```       | adds a function for when the mouse middle clicks up  |
| ```rem_mm_up```       | removes a function for when the mouse middle clicks up  |
| ```add_mr_up```       | adds a function for when the mouse right clicks up  |
| ```rem_mr_up```       | removes a function for when the mouse right clicks up  |
| ```add_scroll_up```   | adds a function for when the scroll wheel goes up  |
| ```rem_scroll_up```   | removes a function for when the scroll wheel goes up  |
| ```add_scroll_down``` | adds a function for when the scroll wheel goes down  |
| ```rem_scroll_down``` | removes a function for when the scroll wheel goes down  |
| ```add_quit_event```  | adds a function for when pygame quits  |
| ```rem_quit_event```  | removes a function for when pygame quits  |
| ```quit```            | cleaning up pygame  |
| ```notify```          | event processor  |

As the main infrastructure controller, this class hopefully prepares some nice upper level functions to use. It contains an instance of the ```KeyboardController``` class and the ```MouseController``` class. On top of other functions, this class includes a quit_events set that will be used for when pygame wants to quit. Additionally, the main pygame event handler runs through this class's notify method. Pygame event types are checked and proper function sets are called. However, each pygame key can only call on one method and should only have one method linked to it.

**add_key_down**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*add to the ```keyboard.key_down_actions``` set*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*add_key_down(pygame_key, action_func) -> None*  

**rem_key_down**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*remove from the ```keyboard.key_down_actions``` set*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*rem_key_down(pygame_key, action_func) -> None*

**add_key_up**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*add to the ```keyboard.key_up_actions``` set*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*add_key_up(pygame_key, action_func) -> None*

**rem_key_up**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*remove from the ```keyboard.key_up_actions``` set*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*rem_key_up(pygame_key, action_func) -> None*

**add_mouse_move**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*add to the ```mouse.mouse_move_actions``` set*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*add_mouse_move(func) -> None*

**rem_mouse_move**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*remove from the ```mouse.mouse_move_actions``` set*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*rem_key_down(func) -> None*

**add_ml_down**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*add to the ```mouse.left_down_actions``` set*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*add_ml_down(func) -> None*

**rem_ml_down**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*remove from the ```mouse.left_down_actions``` set*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*rem_ml_down(func) -> None*

**add_mm_down**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*add to the ```mouse.middle_down_actions``` set*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*add_mm_down(func) -> None*

**rem_mm_down**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*remove from the ```mouse.middle_down_actions``` set*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*rem_mm_down(func) -> None*

**add_mr_down**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*add to the ```mouse.right_down_actions``` set*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*add_mr_down(func) -> None*

**rem_mr_down**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*remove from the ```mouse.right_down_actions``` set*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*rem_mr_down(func) -> None*

**add_ml_up**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*add to the ```mouse.left_up_actions``` set*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*add_ml_up(func) -> None*

**rem_ml_up**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*remove from the ```mouse.left_up_actions``` set*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*rem_ml_up(func) -> None*

**add_mm_up**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*add to the ```mouse.middle_up_actions``` set*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*add_mm_up(func) -> None*

**rem_mm_up**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*remove from the ```mouse.middle_up_actions``` set*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*rem_mm_up(func) -> None*

**add_mr_up**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*add to the ```mouse.right_up_actions``` set*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*add_mr_up(func) -> None*

**rem_mr_up**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*remove from the ```mouse.right_up_actions``` set*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*rem_mr_up(func) -> None*

**add_scroll_up**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*add to the ```mouse.scroll_up_actions``` set*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*add_scroll_up(func) -> None*

**rem_scroll_up**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*remove from the ```mouse.scroll_up_actions``` set*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*rem_scroll_up(func) -> None*

**add_scroll_down**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*add to the ```mouse.scroll_down_actions``` set*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*add_scroll_down(func) -> None*

**rem_scroll_down**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*remove from the ```mouse.scroll_down_actions``` set*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*rem_scroll_down(func) -> None*

**add_quit_event**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*add to the ```quit_events``` set*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*add_quit_event(func) -> None*

**rem_quit_event**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*removes from the ```quit_events``` set*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*rem_quit_event(func) -> None*

**quit**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*cleanup function for when pygame quits*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*quit(None) -> None*  
Iterate through the ```quit_events``` set and call on each function to handle when pygame quits. Functions passed in here should be used to cleanup memory or any ending functions.

**notify**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*event handler*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*notify(event) -> None*  
The main pygame event loop occurs here. Currently, the only event types that are checked include QUIT, MOUSEBUTTONDOWN, MOUSEBUTTONUP, MOUSEMOTION, KEYDOWN, and KEYUP. Proper functions are called to respond to those event types. All mouse related event types will pass in the mouse position to all the functions that are mapped to them.