### One of the most important part of my library. Designed to solve the following problems:

- ##### Avoid the checking result after every `malloc()` and for every function which called `malloc()` inside! 
- ##### Get easy way to `free()` all allocated memory before `exit()` (**_especially_** in case of critical errors and abort program);
> That's header with API: [ft_memory_manager.h](https://github.com/elijahkash/libft/blob/master/includes/ft_memory_manager.h) and this is folder with implementation: [sources/ft_memman/](https://github.com/elijahkash/libft/blob/master/sources/ft_memman)

- ## Error management

Special for memory manager I wrote a simple error handler. But now, it's independent part of library, so you can use it, when it convenient.
> Check [ft_error.h](https://github.com/elijahkash/libft/blob/master/includes/ft_error.h) and [ft_error.c](https://github.com/elijahkash/libft/blob/master/sources/ft_error.c)

- `void ft_error_print(const char *msg)`

Just write `msg` to FD_STDERR (from libft.h) previously pushing a output buffer.
> You may not immediately realize, but it's very useful to not `#include <unistd.h>`, write `ft_strlen()`, push buffer by hands and etc. when you wona just print error, but thats true!

- `void ft_error_exit(const char *msg, int exit_code)`

This func do the same but also it call `exit(exit_code)` (and abort you app, obviously!).

- `void ft_error_free_exit(const char *msg, int exit_code)`

This func do the same but also it call `ft_memman_clean()` (`free()` all memmory allocated by `malloc()`) before `exit(exit_code)`.

## Memory manager API

- #### `void ft_memman_init(void)`

This function **_must be called_** at the beginning of program. Inside the memory manager uses a static dynamic array. It's just a simple repository for storing every pointer to the memory that has been allocated. But, since this is a dynamic array (allocate memory until RAM runs out), it also requires initialization, allocating memory for itself. In case `malloc()` inside this func return `NULL`, `ft_error_exit(ERR_MEMALLOC_MSG, MEMERR_CODE)` will be called!
> `MEMERR_CODE` defined in `ft_memory_manager.h` (`0` by default). If you want your application to return NOT `0` in case of a memory allocation failure, change it!

- #### `void ft_memman_clean(void)`

This function **_must be called_** at the end of program (or before `exit()`). It iterates over all stored pointers and `free()` them. After it free memory under himself. So, if you are not a fool, all allocated memory will be guaranteed to be freed! 