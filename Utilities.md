# ![vn](https://user-images.githubusercontent.com/77579421/167699491-b0029820-918d-4774-8224-80aee334b4d0.png) About Utilies ![vn](https://user-images.githubusercontent.com/77579421/167699536-270c69b6-abe7-4258-b9d9-f23aed9433f3.png)

![vn_info](https://user-images.githubusercontent.com/77579421/167699561-6258676b-d4aa-44c5-9331-7db1783ea000.png) In this library utilities uses for functions in library. But if you want to use this section you are able to use these functions.

![vn_example](https://user-images.githubusercontent.com/77579421/167700271-f99b5ce4-058c-44fe-9df3-77651aa76ec5.png) What you need to do? ![vn_example](https://user-images.githubusercontent.com/77579421/167700271-f99b5ce4-058c-44fe-9df3-77651aa76ec5.png)
```c
#define VN_IMPLEMENTATION /* UNLOCK THE CODE */
#define VN_UTIL /* UNLOCK THE UTIL SECTION */
#include "vn.h" /* INCLUDING THE LIBRARY */
```
![vn_info](https://user-images.githubusercontent.com/77579421/167699561-6258676b-d4aa-44c5-9331-7db1783ea000.png) As you can see there is no difference between 'VN_IMPLEMENTATION'. Only you need to do same thing.

![vn_warn](https://user-images.githubusercontent.com/77579421/167700851-0072cfed-b55b-4775-9661-88dc5568eee7.png) You don't need to use this section, only if you want to use. ![vn_warn](https://user-images.githubusercontent.com/77579421/167700851-0072cfed-b55b-4775-9661-88dc5568eee7.png)

# ![vn](https://user-images.githubusercontent.com/77579421/167699491-b0029820-918d-4774-8224-80aee334b4d0.png) Functions ![vn](https://user-images.githubusercontent.com/77579421/167699536-270c69b6-abe7-4258-b9d9-f23aed9433f3.png)

![vn_info](https://user-images.githubusercontent.com/77579421/167699561-6258676b-d4aa-44c5-9331-7db1783ea000.png) So what you have this section?
* **vnu_get_repeat(char** ***str, char chr);** _Get character repeat times in a string._
* **vnu_get_char_instantly();** _Get character without '<Return>' key._
* **vnu_get_terminal_size(struct vn_init vn);** _Get terminal sizes to 'vn_init'. (Only for linux)_
* **vnu_hex_number(int number, int left_side);** _Number to hex._
* **vnu_hex_letter(char letter, int left_side);** _Letter to hex._