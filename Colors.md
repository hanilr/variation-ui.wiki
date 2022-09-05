# ![vn](https://user-images.githubusercontent.com/77579421/164947274-b3917532-3ab8-4901-b30a-16942ba77f20.png) How colors work ![vn](https://user-images.githubusercontent.com/77579421/164947276-6f3d7754-cde1-4169-9154-087797016fbc.png)

![vn_info](https://user-images.githubusercontent.com/77579421/164947285-2c10212d-7bf4-4c65-bbb9-ff0493537f65.png) Did you ever heard the tragedy of darth Plagueis? If you heard, good for you, but its out of context. But if you heard the ascii escape sequence you would understand what I'm talking about. Yes, this library made completely with ascii escape sequence. So, what is ascii escape sequence? You can find out [here](https://gist.github.com/fnky/458719343aabd01cfb17a3a4f7296797). So your terminal must support to ascii escape sequence to using this library.

![vn_warn](https://user-images.githubusercontent.com/77579421/164947459-76e929cd-382a-4211-b923-3d0aff03e40b.png) Some terminals may not support or not completely support ascii escape sequence.

# ![vn](https://user-images.githubusercontent.com/77579421/164948020-4be9b5dd-c0ed-4319-9a18-2af24ece7ca2.png) Example ![vn](https://user-images.githubusercontent.com/77579421/164948024-f5b83f7a-d33c-4320-b288-5ef5ac7fba36.png)

![vn_info](https://user-images.githubusercontent.com/77579421/164947501-6cd03823-2331-4556-919a-964bfc9b07ce.png) So, how can we use colors? No need to explain anything, you can clearly understand with take a look to code.
> You can use 2 type of function: 'vn_hex_color()' and 'vn_rgb_color()' for use hex or rgb color codes to make strings colourful.

![vn_example](https://user-images.githubusercontent.com/77579421/164947556-c709f155-4950-41dc-9b4a-5a4e1ec1e85a.png) Let's do it! ![vn_example](https://user-images.githubusercontent.com/77579421/164947563-cb3cd510-dd78-4fc8-97dd-f5604a1f42bd.png)
```c
#include <stdio.h> /* STANDARD INPUT/OUTPUT LIBRARY */

#define VN_UI_IMPLEMENTATION /* DO NOT FORGET THIS */
#define VN_COLOR /* FOR COLOR SECTION */
#include "vn_ui.h" /* INCLUDE AFTER DEFINE */

int main()
{
   struct vn_init vn; /* FIRST OF ALL DEFINE WINDOW NAME */
   vn.width = 20; /* WINDOW WIDTH */
   vn.height = 2; /* WINDOW HEIGHT */
   vn.pos_x = 2; /* START ROW POSITION */
   vn.pos_y = 2; /* START COLUMN POSITION */

   struct vnc_color white; /* IF STRUCT NAME WAS A NAME OF THE COLOR THEN YOU CAN UNDERSTAND MUCH EASIER */
   white.is_fore = 0; /* 'is_fore' FOR IS FOREGROUND OR BACKGROUND. IF 'is_fore = 0' THEN YES FOR FOREGROUND, IF 'is_fore = 1' THEN FOR BACKGROUND */
   white.color = vn_hex_color("ffffff", white.is_fore); /* YOU ONLY NEED A HEX CODE TO DEFINE A COLOR */   
   
   struct vnc_color black;
   black.is_fore = 1; /* FOR BACKGROUND */
   black.color = vn_rgb_color(0, 0, 0, black.is_fore);

   vn_clear(); /* CLEAR THE TERMINAL SCREEN */
   vn_gotoxy(vn.pos_x, vn.pos_y); /* GO TO CERTAIN POSITION */
   vn_print("Hey is this text with color?", white.color, black.color, text_bold); /* YOU CAN FIND TEXT STYLES IN 'src/lib/vn_conf.h' or 'vn.h' */

   vn_end(vn); /* ONLY NEED TO USE 'vn_init' */
   return 0;
}
```
![vn_info](https://user-images.githubusercontent.com/77579421/164947828-653c8270-5786-4680-aed0-35cedf5c2742.png) Did you see? Its that simple. If you need information about how to convert hex to color you can take a look in 'src/vn_util.c' or 'vn.h'.