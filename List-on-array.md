### My own implementation of a lists on `C`. For best performance implemented using array!

> This is the header with API: [ft_list_on_arr.h](https://github.com/elijahkash/libft/blob/master/includes/ft_list_on_arr.h) and this is the implementation folder: [sources/ft_list_on_arr/](https://github.com/elijahkash/libft/blob/master/sources/ft_list_on_arr)

> If you are confused and do not understand why I bother with implementing a list on an array, read [this](http://kejser.org/the-effect-of-cpu-caches-and-memory-access-patterns/) or [this](https://habr.com/ru/post/281929/) or [google](https://www.google.com/) something like `array vs list`, `access memory time/test` or etc.

- ## Structure
```
typedef struct			s_alst_item
{
	size_t			self;
	size_t			next;
}				t_alst_item;

typedef struct			s_list_on_arr
{
	void *restrict		mem;
	__uint64_t *restrict	free_space_mask;
	void *restrict		items;
	t_alst_item *restrict	list;
	size_t			head;
	size_t			tail;
	size_t			curlen;
	size_t			item_size;
	size_t			max_size;
}				t_alst;
```
[[images/alst_structure.png]]
> This is a dynamic structure! If the reserved memory is over, reallocation will be made with a 2-fold increase in size! 

- #### `# define ALST_SPEC_VALUE	((size_t)(0 - 1))`

This is a special value (aka `NULL` for classic list) to indicate empty value.
If `curlen = 0` `head == tail == ALST_SPEC_VALUE`
Also `tail.next` always equal `ALST_SPEC_VALUE`.

- ## Example №1