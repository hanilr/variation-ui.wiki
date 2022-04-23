![vn_info](https://user-images.githubusercontent.com/77579421/164948266-12aff23e-7862-4f7a-9944-8ad4a5490086.png) Do you need convenience widgets? If you do need, this library has 5 of pre-prepared function!

* **vn_bg(int pos_x, int pos_y, int width, int height, char** ***bg_color);** _Set background_
* **vn_label(int pos_x, int pos_y, int width, int height, char** ***fg_color, char** ***bg_color, char** ***text_style, char** ***str);** _Set label_
* **vn_progress(int pos_x, int pos_y, int width, int height, char** ***progress_frame_color, char** ***progress_color, int progress_value);** _Set progress bar_
* **vn_list(int pos_x, int pos_y, int width, int height, char** ***list_fg_color, char** ***list_bg_color, char** ***list_title, char** ***list_content);** _Set list label_

![vn_info](https://user-images.githubusercontent.com/77579421/164948542-9f3e497e-9831-4335-a4fb-e728e7fc671f.png) So how can we use? Apparently you need to use 'VN_COLOR' again (Because of colors). 

![vn_warn](https://user-images.githubusercontent.com/77579421/164948624-65b88c6e-ca3c-4166-9614-e7c95a29b447.png) But if you don't want to use color you can simply skip arguments with like `vn_label(1, 1, 20, 10, "", "", "", "It's a label!")`

# ![vn](https://user-images.githubusercontent.com/77579421/164948660-26564ad2-6223-4189-860f-5ef892fb7f2a.png) Set background color ![vn](https://user-images.githubusercontent.com/77579421/164948665-012e7121-4f2d-49e3-b55a-53eefbccdfdb.png)


![vn_example](https://user-images.githubusercontent.com/77579421/164948645-c1ded9d7-089a-4188-a60d-d60e6af37df8.png) Example ![vn_example](https://user-images.githubusercontent.com/77579421/164948654-22e529e8-e220-4dcb-b313-85bd2b266d66.png)
```c
#include <stdio.h> /* STANDARD INPUT/OUTPUT LIBRARY */

#define VN_IMPLEMENTATION /* DO NOT FORGET THIS */
#define VN_COLOR /* FOR COLOR SECTION */
#define VN_WIDGET /* FOR WIDGET SECTION */
#include "vn.h" /* INCLUDE AFTER DEFINE */

int main()
{
   struct vn_init vn; /* FIRST OF ALL DEFINE WINDOW NAME */
   vn.width = 20; /* WINDOW WIDTH */
   vn.height = 10; /* WINDOW HEIGHT */
   vn.pos_x = 2; /* START ROW POSITION */
   vn.pos_y = 2; /* START COLUMN POSITION */

   struct vnc_color white; /* IF STRUCT NAME WAS A NAME OF THE COLOR THEN YOU CAN UNDERSTAND MUCH EASIER */
   white.is_fore = 0; /* 'is_fore' FOR IS FOREGROUND OR BACKGROUND. IF 'is_fore = 1' THEN YES FOR FOREGROUND, IF 'is_fore = 0' THEN FOR BACKGROUND */
   white.color = vn_color("ffffff", white.is_fore); /* YOU ONLY NEED A HEX CODE TO DEFINE A COLOR */   

   vn_clear(); /* CLEAR THE TERMINAL SCREEN */
   vn_gotoxy(vn.pos_x, vn.pos_y); /* GO TO CERTAIN POSITION */
   vn_bg(vn.pos_x, vn.pos_y, 20, 10, white.color);

   vn_end(vn); /* ONLY NEED TO USE 'vn_init' */
   return 0;
}
```
![vn_info](https://user-images.githubusercontent.com/77579421/164948763-7a3ed0fd-215a-4a39-b95e-df68af3aa43d.png) This function only do set background color.

# ![vn](https://user-images.githubusercontent.com/77579421/164948776-25189168-76d0-459d-93f9-bc23f6232006.png) Frame ![vn](https://user-images.githubusercontent.com/77579421/164948779-106de6df-4f42-4b33-9599-c3b5fe8ea4bb.png)

![vn_example](https://user-images.githubusercontent.com/77579421/164948645-c1ded9d7-089a-4188-a60d-d60e6af37df8.png) Example ![vn_example](https://user-images.githubusercontent.com/77579421/164948654-22e529e8-e220-4dcb-b313-85bd2b266d66.png)
```c
#include <stdio.h> /* STANDARD INPUT/OUTPUT LIBRARY */

#define VN_IMPLEMENTATION /* DO NOT FORGET THIS */
#define VN_COLOR /* FOR COLOR SECTION */
#define VN_WIDGET /* FOR WIDGET SECTION */
#include "vn.h" /* INCLUDE AFTER DEFINE */

int main()
{
   struct vn_init vn; /* FIRST OF ALL DEFINE WINDOW NAME */
   vn.width = 20; /* WINDOW WIDTH */
   vn.height = 10; /* WINDOW HEIGHT */
   vn.pos_x = 2; /* START ROW POSITION */
   vn.pos_y = 2; /* START COLUMN POSITION */

   struct vnc_color white; /* IF STRUCT NAME WAS A NAME OF THE COLOR THEN YOU CAN UNDERSTAND MUCH EASIER */
   white.is_fore = 0; /* 'is_fore' FOR IS FOREGROUND OR BACKGROUND. IF 'is_fore = 1' THEN YES FOR FOREGROUND, IF 'is_fore = 0' THEN FOR BACKGROUND */
   white.color = vn_color("ffffff", white.is_fore); /* YOU ONLY NEED A HEX CODE TO DEFINE A COLOR */

   struct vnc_color gray;
   gray.is_fore = 1; /* FOR FOREGROUND */
   gray.color = vn_color("303030", gray.is_fore);

   vn_clear(); /* CLEAR THE TERMINAL SCREEN */
   vn_gotoxy(vn.pos_x, vn.pos_y); /* GO TO CERTAIN POSITION */
   vn_frame(vn.pos_x, vn.pos_y, 20, 10, gray.color, white.color, '|', '-');

   vn_end(vn); /* ONLY NEED TO USE 'vn_init' */
   return 0;
}
```
![vn_info](https://user-images.githubusercontent.com/77579421/164948889-89ae861a-e6e3-4ee5-8841-42895442e697.png) This function only do make a frame with or without color.

# ![vn](https://user-images.githubusercontent.com/77579421/164948776-25189168-76d0-459d-93f9-bc23f6232006.png) Label ![vn](https://user-images.githubusercontent.com/77579421/164948779-106de6df-4f42-4b33-9599-c3b5fe8ea4bb.png)

![vn_example](https://user-images.githubusercontent.com/77579421/164948645-c1ded9d7-089a-4188-a60d-d60e6af37df8.png) Example ![vn_example](https://user-images.githubusercontent.com/77579421/164948654-22e529e8-e220-4dcb-b313-85bd2b266d66.png)
```c
#include <stdio.h> /* STANDARD INPUT/OUTPUT LIBRARY */

#define VN_IMPLEMENTATION /* DO NOT FORGET THIS */
#define VN_COLOR /* FOR COLOR SECTION */
#define VN_WIDGET /* FOR WIDGET SECTION */
#include "vn.h" /* INCLUDE AFTER DEFINE */

int main()
{
   struct vn_init vn; /* FIRST OF ALL DEFINE WINDOW NAME */
   vn.width = 20; /* WINDOW WIDTH */
   vn.height = 10; /* WINDOW HEIGHT */
   vn.pos_x = 2; /* START ROW POSITION */
   vn.pos_y = 2; /* START COLUMN POSITION */

   struct vnc_color white; /* IF STRUCT NAME WAS A NAME OF THE COLOR THEN YOU CAN UNDERSTAND MUCH EASIER */
   white.is_fore = 0; /* 'is_fore' FOR IS FOREGROUND OR BACKGROUND. IF 'is_fore = 1' THEN YES FOR FOREGROUND, IF 'is_fore = 0' THEN FOR BACKGROUND */
   white.color = vn_color("ffffff", white.is_fore); /* YOU ONLY NEED A HEX CODE TO DEFINE A COLOR */

   struct vnc_color gray;
   gray.is_fore = 1; /* FOR FOREGROUND */
   gray.color = vn_color("303030", gray.is_fore);

   vn_clear(); /* CLEAR THE TERMINAL SCREEN */
   vn_gotoxy(vn.pos_x, vn.pos_y); /* GO TO CERTAIN POSITION */
   vn_label(vn.pos_x, vn.pos_y, 20, 10, gray.color, white.color, text_italic, "This is a label with or without colors!");

   vn_end(vn); /* ONLY NEED TO USE 'vn_init' */
   return 0;
}
```
![vn_info](https://user-images.githubusercontent.com/77579421/164948965-0add88af-a447-4499-ba2d-c97704180648.png) If a word can't fit to certain line will move new line. If string too long (as height) for label then last 3 character will be '...'

# ![vn](https://user-images.githubusercontent.com/77579421/164948776-25189168-76d0-459d-93f9-bc23f6232006.png) Progress bar ![vn](https://user-images.githubusercontent.com/77579421/164948779-106de6df-4f42-4b33-9599-c3b5fe8ea4bb.png)

![vn_example](https://user-images.githubusercontent.com/77579421/164948645-c1ded9d7-089a-4188-a60d-d60e6af37df8.png) Example ![vn_example](https://user-images.githubusercontent.com/77579421/164948654-22e529e8-e220-4dcb-b313-85bd2b266d66.png)
```c
#include <stdio.h> /* STANDARD INPUT/OUTPUT LIBRARY */

#define VN_IMPLEMENTATION /* DO NOT FORGET THIS */
#define VN_COLOR /* FOR COLOR SECTION */
#define VN_WIDGET /* FOR WIDGET SECTION */
#include "vn.h" /* INCLUDE AFTER DEFINE */

int main()
{
   struct vn_init vn; /* FIRST OF ALL DEFINE WINDOW NAME */
   vn.width = 20; /* WINDOW WIDTH */
   vn.height = 10; /* WINDOW HEIGHT */
   vn.pos_x = 2; /* START ROW POSITION */
   vn.pos_y = 2; /* START COLUMN POSITION */

   struct vnc_color white; /* IF STRUCT NAME WAS A NAME OF THE COLOR THEN YOU CAN UNDERSTAND MUCH EASIER */
   white.is_fore = 0; /* 'is_fore' FOR IS FOREGROUND OR BACKGROUND. IF 'is_fore = 1' THEN YES FOR FOREGROUND, IF 'is_fore = 0' THEN FOR BACKGROUND */
   white.color = vn_color("ffffff", white.is_fore); /* YOU ONLY NEED A HEX CODE TO DEFINE A COLOR */

   struct vnc_color gray;
   gray.is_fore = 1; /* FOR FOREGROUND */
   gray.color = vn_color("303030", gray.is_fore);

   vn_clear(); /* CLEAR THE TERMINAL SCREEN */
   vn_gotoxy(vn.pos_x, vn.pos_y); /* GO TO CERTAIN POSITION */
   vn_progress(vn.pos_x, vn.pos_y, 20, 10, white.color, gray.color, 10);

   vn_end(vn); /* ONLY NEED TO USE 'vn_init' */
   return 0;
}
```
![vn_info](https://user-images.githubusercontent.com/77579421/164949034-53b6b2e2-480f-4218-b1b3-f3de766c513c.png) This function also work with loops.
```c
   int i = 0;
   while(i > 10)
   {
      /* DO SOMETHING */
      vn_progress(vn.pos_x, vn.pos_y, 20, 10, white.color, gray.color, i);
      i+=2;
   }
```

# ![vn](https://user-images.githubusercontent.com/77579421/164948776-25189168-76d0-459d-93f9-bc23f6232006.png) List ![vn](https://user-images.githubusercontent.com/77579421/164948779-106de6df-4f42-4b33-9599-c3b5fe8ea4bb.png)

![vn_example](https://user-images.githubusercontent.com/77579421/164948645-c1ded9d7-089a-4188-a60d-d60e6af37df8.png) Example ![vn_example](https://user-images.githubusercontent.com/77579421/164948654-22e529e8-e220-4dcb-b313-85bd2b266d66.png)
```c
#include <stdio.h> /* STANDARD INPUT/OUTPUT LIBRARY */

#define VN_IMPLEMENTATION /* DO NOT FORGET THIS */
#define VN_COLOR /* FOR COLOR SECTION */
#define VN_WIDGET /* FOR WIDGET SECTION */
#include "vn.h" /* INCLUDE AFTER DEFINE */

int main()
{
   struct vn_init vn; /* FIRST OF ALL DEFINE WINDOW NAME */
   vn.width = 20; /* WINDOW WIDTH */
   vn.height = 10; /* WINDOW HEIGHT */
   vn.pos_x = 2; /* START ROW POSITION */
   vn.pos_y = 2; /* START COLUMN POSITION */

   struct vnc_color white; /* IF STRUCT NAME WAS A NAME OF THE COLOR THEN YOU CAN UNDERSTAND MUCH EASIER */
   white.is_fore = 0; /* 'is_fore' FOR IS FOREGROUND OR BACKGROUND. IF 'is_fore = 1' THEN YES FOR FOREGROUND, IF 'is_fore = 0' THEN FOR BACKGROUND */
   white.color = vn_color("ffffff", white.is_fore); /* YOU ONLY NEED A HEX CODE TO DEFINE A COLOR */

   struct vnc_color gray;
   gray.is_fore = 1; /* FOR FOREGROUND */
   gray.color = vn_color("303030", gray.is_fore);

   vn_clear(); /* CLEAR THE TERMINAL SCREEN */
   vn_gotoxy(vn.pos_x, vn.pos_y); /* GO TO CERTAIN POSITION */
   vn_list(vn.pos_x, vn.pos_y, 20, 10, gray.color, white.color, "Title", "|This is| A content|list and|yes!|");

   vn_end(vn); /* ONLY NEED TO USE 'vn_init' */
   return 0;
}
```
![vn_info](https://user-images.githubusercontent.com/77579421/164949125-9326f80c-d83e-4017-bfb3-4dcd2c97d71f.png) In 'list_content' you need to use '|' for seperating clauses.



