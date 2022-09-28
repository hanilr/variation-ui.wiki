# ![vn](https://user-images.githubusercontent.com/77579421/164946278-a6c4b677-cd36-48d5-87dc-67e728cc8b36.png) Terminal UI Functions ![vn](https://user-images.githubusercontent.com/77579421/164946282-29d0fa0d-84d5-4fca-b8e8-6a1f400e57ef.png)

![vn_warn](https://user-images.githubusercontent.com/77579421/164946308-d0790c04-de78-48da-8015-cc7ca4ab7752.png) Only you need 'VN_UI_IMPLEMENTATION' to use this functions.

![vn_info](https://user-images.githubusercontent.com/77579421/164946312-ed4d4762-a976-441d-9a8a-b9cc28558c1e.png) Functions:
* **vn_cursor_visibility(int boolean);** _Set visibility of the terminal cursor. If 'boolean' is 1 then cursor is visible, if 'boolean' is 0 then cursor is invisible._
> 'boolean' has int data type because not mixed up ansi-c to c++.
* **vn_clear();** _Clear terminal screen._
* **void vn_gotoxy(int pos_x, int pos_y);** _Go to certain positions in terminal._
* **void vn_savexy();** _Save current terminal cursor position._
* **void vn_restorexy();** _Restore saved terminal cursor position._
* **void vn_print(char** ***str, char** ***fg_color, char** ***bg_color, char** ***str_style);** _Print with color and text style_
> Need 'VN_COLOR' to use 'fg_color' and 'bg_color', but you can find text styles in `src/lib/vn_conf.h` or 'vn.h' for 'str_style'.

# ![vn](https://user-images.githubusercontent.com/77579421/164946682-49bbf0a3-db4d-4d51-80f6-b95ca6268263.png) Starting and ending ![vn](https://user-images.githubusercontent.com/77579421/164946693-41cee490-1922-4320-a256-76f1e5e21a1b.png)

![vn_info](https://user-images.githubusercontent.com/77579421/164946706-ec07144b-6b1d-44a2-8992-fe7c45b5bd61.png) For starting I'm highly recommend to use 'vn_init' struct for define window start positions, width and heights. And also I'm highly recommend to use 'vn_end' function to end of the code. Because when 'vn_gotoxy' functions used cursor going to certain position but not come back you can use 'vn_gotoxy' function to go to end of the terminal line but that method may confuse you and can be bad for readable code. If you used 'vn_init' struct to define you only need to use 'vn_end' function.

![vn_example](https://user-images.githubusercontent.com/77579421/164946905-7fb8f278-a7e3-46f5-b361-4fee75f75812.png) Let's try ![vn_example](https://user-images.githubusercontent.com/77579421/164946927-f417f1fe-452c-49fb-b912-4b980675dbce.png)
```c
#include <stdio.h> /* STANDARD INPUT/OUTPUT LIBRARY */

#define VN_UI_IMPLEMENTATION /* DO NOT FORGET THIS */
#include "../../vn_ui.h" /* INCLUDE AFTER DEFINE */

int main()
{
   struct vn_init vn; /* FIRST OF ALL DEFINE WINDOW NAME */
   vn.width = 20; /* WINDOW WIDTH */
   vn.height = 2; /* WINDOW HEIGHT */
   vn.pos_x = 2; /* START ROW POSITION */
   vn.pos_y = 2; /* START COLUMN POSITION */

   vn_clear(); /* CLEAR THE TERMINAL SCREEN */
   vn_gotoxy(vn.pos_x, vn.pos_y); /* GO TO CERTAIN POSITION */
   printf("I'm going to %d and %d! [1]", vn.pos_x, vn.pos_y);
   
   vn_savexy();
   vn.pos_x = 5;
   vn.pos_y = 5;
   vn_gotoxy(vn.pos_x, vn.pos_y);
   printf("I saved my location and moved here! [2]");
   
   vn_restorexy();
   printf(" | I restored my location and moved a new line! [3]");

   vn_end(vn); /* ONLY NEED TO USE 'vn_init' */
   return 0;
}
```
![vn_info](https://user-images.githubusercontent.com/77579421/164947159-ddf0d1d3-fd0d-4068-825c-ce0d7aaa2b74.png) As you can see this code pretty readable and simple.









 