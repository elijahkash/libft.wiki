#### The output buffer allows you to significantly speed up the process of outputting information to file descriptor (fd).  It also supports the ability to work simultaneously with an unlimited number of `fd` (by creating his own buffer for every `fd`). Used by `ft_printf()`
> This is header with API: [ft_outbuff.h](https://github.com/elijahkash/libft/blob/master/includes/ft_outbuff.h) and this is the implementation folder: [sources/ft_outbuff/](https://github.com/elijahkash/libft/blob/master/sources/ft_outbuff)

- ##### `int ft_buf_add(int fd, const char *str, size_t len);`

Add to buffer for `fd` `len` bytes from `str`. If buffer for this `fd` not exist - create it (by alloc mem). If during the writing to the buffer it's filled, it's printed (by calling `void ft_force_outbuff(t_outbuff *buff)`. The remainder is stored in the buffer.

- ##### `void ft_force_buff(void);`

Immediately push all buffers for all `fd`, calling for each one `void ft_force_outbuff(t_outbuff *buff)` and delete it (free memory). Must be called at the end of the program (before memman_clean).

- ##### `void ft_force_buff_fd(int fd);`

Call `void ft_force_outbuff(t_outbuff *buff)` for buffer for `fd`. If buffer for this `fd` not exist - create it (by alloc mem).

- ##### `t_outbuff *ft_get_outbuff_item(int fd);`

Find and return pointer to buffer for `fd`. Create it, if not exist. Used `t_list` for stored list of buffers.

- ##### `int ft_buff_add_to_outbuff(t_outbuff *buff, const char *str, size_t len);`

Add to `buff` `len` bytes from `str`. `buff` should be valid. If during the writing to the buffer it's filled, it's printed (by calling `void ft_force_outbuff(t_outbuff *buff)`. The remainder is stored in the buffer.

- ##### `void ft_force_outbuff(t_outbuff *buff);`

Get pointer to particular buffer and write all data from it to `buff->fd` (by single `write()`). Clear buff (set it length to `0`).

If `char *ft_get_g_outstr(void);` from [ft_outbuff_dst.h](https://github.com/elijahkash/libft/blob/master/includes/ft_outbuff_dst.h) return value different form `NULL`, instead `write()` to `buff->fd` copy all data to pointer returned `ft_get_g_outstr(void)` and clear buff (set it length to `0`). Pointer in [g_outstr](https://github.com/elijahkash/libft/blob/master/sources/ft_outbuff/ft_outbuff_dst.c) must be valid and memory for result should be pre-allocated.
> For example, this feature used in `ft_printf()` to simulate behaviour `snprintf()`. You may found it useful too.

> [GO TO NEXT PAGE --->](https://github.com/elijahkash/libft/wiki/Memory-manager)