### Controller
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*handles mouse and keyboard input*

These controllers holds sets of functions that will be called on when a specific key or mouse button is pressed. Actions happen on key down as well as key up, which is the same thing with mouse presses. Functions will be called on an event basis in the pygame infrastructure. Since these functions are held in sets, their order cannot be guaranteed. Additionally, a copy is made through the iteration, thus having a function remove another one will still call the other function.

* KeyboardController
* MouseController
* InputController

#### KeyboardController
```() -> KeyboardController  ```

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*holds the different keyboard functions*

This class only holds two sets: one for key-up and the other for key-down. Set elements are tuples that consist of the pygame key and the function to be called on.

#### MouseController
```() -> MouseController  ```

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*holds the different mouse functions*

There are nine separate sets to hold mouse functions. Left down, left up, middle down, middle up, right down, right up, scroll down, scroll up, and mouse move. The elements of these sets are functions. 

#### InputController
```(event_manager) -> MouseController  ```

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*generalized input handler*

| Function    | Description  |
| :---------- | :----------- |
| ```add_key_down```    | adds a key down function     |  
| ```rem_key_down```    | removes a key down function  |
| ```add_key_up```      | adds a key up function       |  
| ```rem_key_up```      | removes a key up function    |
| ```add_mouse_move```  | Description  |
| ```rem_mouse_move```  | Description  |
| ```add_ml_down```     | Description  |
| ```rem_ml_down```     | Description  |
| ```add_mm_down```     | Description  |
| ```rem_mm_down```     | Description  |
| ```add_mr_down```     | Description  |
| ```rem_mr_down```     | Description  |
| ```add_ml_up```       | Description  |
| ```rem_ml_up```       | Description  |
| ```add_mm_down```     | Description  |
| ```rem_mm_down```     | Description  |
| ```add_mr_down```     | Description  |
| ```rem_mr_down```     | Description  |
| ```add_scroll_up```   | Description  |
| ```rem_scroll_up```   | Description  |
| ```add_scroll_down``` | Description  |
| ```rem_scroll_down``` | Description  |
| ```add_quit_event```  | Description  |
| ```rem_quit_event```  | Description  |
| ```quit```            | Description  |
| ```notify```          | Description  |






Paragraph description of this class.

There are eight separate sets to hold mouse functions. Left down, left up, middle down, middle up, right down, right up, scroll down, and scroll up. These sets only contain functions. 