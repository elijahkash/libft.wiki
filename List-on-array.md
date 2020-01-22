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
```
#include <libft.h>

void	print(void *data)
{
	ft_printf("%d ", *(int *)data);
}

void	test(void)
{
	t_alst	lst[1];

	alst_init(lst, sizeof(int), 2);

	alst_add_head(lst, ft_i(10));
	alst_add_tail(lst, ft_i(20));
	alst_add_tail(lst, ft_i(30));
	alst_add_head(lst, ft_i(40));
	alst_add_after(lst, lst->head ,ft_i(50));
	alst_map(lst, print);

	alst_del(lst);
	return ;
}

int	main(void)
{
	ft_memman_init();
	test();
	ft_printf("\n");
	ft_force_buff();
	ft_memman_clean();
	return (0);
}
```
Output:
```
> a.out
40 50 10 20 30
```

- ## Example №2
Implementation of the `alst_map()` function (traversal of the list):
```
void	alst_map(t_alst *restrict self, void (*func)(void *))
{
	size_t		cur;
	t_alst_item	tmp;

	cur = self->head;
	while (cur != ALST_SPEC_VALUE)
	{
		tmp = self->list[cur];
		func(alst(self, tmp.self));
		cur = tmp.next;
	}
}
```