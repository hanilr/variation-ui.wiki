## ![vn](https://user-images.githubusercontent.com/77579421/164915981-1ec4a35f-0655-4ac3-b8de-1d7b465be09b.png) Working with a single-header library ![vn](https://user-images.githubusercontent.com/77579421/164915997-e6ca0b71-70bc-402a-b4f5-6f9a9ecb2949.png)

![vn_warn](https://user-images.githubusercontent.com/77579421/164914568-c970e088-4a46-42f6-8c01-c8831842669c.png) You need to define ` #define VN_UI_IMPLEMENTATION ` before ` #include "vn_ui.h" `
```c
#define VN_UI_IMPLEMENTATION
#include "vn_ui.h"
```
![vn_info](https://user-images.githubusercontent.com/77579421/164914586-3a07c7ba-2581-4a80-ac31-21241f814dbf.png) Because in header file codes are locked and when you define this name you unlock the code. This information is important, because generally if you want to use single-header library you need to use this method.

![vn_example](https://user-images.githubusercontent.com/77579421/164914727-7eb0b363-f8e6-41da-87c5-4104920a23c2.png) Lets try this method ![vn_example](https://user-images.githubusercontent.com/77579421/167700092-57d8d827-c144-4097-891d-9a9f14703907.png)
```c
#include <stdio.h> /* STANDARD INPUT/OUTPUT LIBRARY */

#define VN_UI_IMPLEMENTATION /* UNLOCK THE CODE */
#include "vn_ui.h" /* INCLUDING THE LIBRARY */

int main()
{
   vn_clear(); /* TERMINAL SCREEN CLEAR */

   return 0;
}
```
![vn_info](https://user-images.githubusercontent.com/77579421/164914870-0aa128f5-2d38-4f7c-89a6-e5e26c7e73c6.png) In this code you included the library then used terminal screen clear function.

## ![vn](https://user-images.githubusercontent.com/77579421/164916043-3ff49bbc-d925-4882-acea-e37436f3cbbd.png) Information about sections of this library ![vn](https://user-images.githubusercontent.com/77579421/164916049-0f9885c6-4c9b-4465-a320-a4dc9d5a0b0a.png)

![vn_warn](https://user-images.githubusercontent.com/77579421/164915063-898d00da-43d5-46f3-a550-d6bb1baf550b.png) You can use 3 more of them for this library
* **'VN_UI_IMPEMENTATION':** _Unlock the variation-ui code_
* **'VN_UTIL':** _Unlock the utility section_
* **'VN_COLOR':** _Unlock the color section_
* **'VN_WIDGET':** _Unlock the widget section_

![vn_info](https://user-images.githubusercontent.com/77579421/164915127-d02d6d1c-d826-4c6f-bcd6-b20dfdd50e56.png) Basically they all have the same meaning, each section in the library is divided into categories and you have to define the name of that section to use it.
* **'VN_UTIL':** _If you want to use library exclusive functions you need to define this name._

* **'VN_COLOR':** _If you want to use custom colors you need to define this name._

* **'VN_WIDGET':** _If you need more basic but effective ui functions you need to define this name. (Require 'VN_COLOR' for colors)_

> You can find informations about this sections in the wiki.

## ![vn](https://user-images.githubusercontent.com/77579421/164915981-1ec4a35f-0655-4ac3-b8de-1d7b465be09b.png) Security System ![vn](https://user-images.githubusercontent.com/77579421/164915997-e6ca0b71-70bc-402a-b4f5-6f9a9ecb2949.png)

![vn_warn](https://user-images.githubusercontent.com/77579421/164914568-c970e088-4a46-42f6-8c01-c8831842669c.png) There is 3 ways to secure functions.
```c
struct vn_uis /* '0' STOP FUNCTION WHEN ERROR RECEIVED */
{ /* '1' DON'T STOP FUNCTION WHEN ERROR RECEIVED */
    int ui_security; /* ONLY '0', '1' AND '2' CAN PROCESS */
}; /* '2' DON'T DO ANYTHING WHEN ERROR RECEIVED */
```

![vn_info](https://user-images.githubusercontent.com/77579421/164914586-3a07c7ba-2581-4a80-ac31-21241f814dbf.png) As you can see if function you want to use has error handling situation. You need to define this struct.

![vn_example](https://user-images.githubusercontent.com/77579421/164914727-7eb0b363-f8e6-41da-87c5-4104920a23c2.png) How to use it? ![vn_example](https://user-images.githubusercontent.com/77579421/167700092-57d8d827-c144-4097-891d-9a9f14703907.png)
```c
struct vn_uis vns; /* DEFINE ERROR HANDLING SITUATION */
vns.ui_security = 0; /* STOP FUNCTION WHEN ERROR RECEIVED */
vns.ui_security = 1; /* DON'T STOP FUNCTION BUT PRINT REASON WHEN ERROR RECEIVED */
vns.ui_security = 2; /* DON'T DO ANYTHING WHEN ERROR RECEIVED */
```

![vn_warn](https://user-images.githubusercontent.com/77579421/164914568-c970e088-4a46-42f6-8c01-c8831842669c.png) Currently workable functions:
* 'vn_color()'