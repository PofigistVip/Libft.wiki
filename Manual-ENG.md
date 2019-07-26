# Welcome to the Libft wiki!

## Memory functions
* `void *ft_memalloc(size_t size)` - allocates a zeroed memory block of size **size** and returns a pointer to its beginning. Returns NULL if no memory has been allocated.
* `void ft_memdel(void **ap)` - frees the memory for the passed pointer and nulls the pointer.
* `void *ft_realloc(void *src, size_t old_size, size_t new_size)` - allocates a memory block of the new size, and copies the data from the **src**. The **srs** block is freed. Returns a pointer to a new memory block or **NULL** in case of an error.
* `void ft_bzero(void *s, size_t n)` - sets in 0x0 **n** bytes of memory starting from the address passed by the pointer **s**.
* `void *ft_memset(void *b, int c, size_t len)` - sets the **len** bytes starting with the **b** address to value (unsigned char)**c**. Returns a pointer to the beginning of the block (**b**).
* `void *ft_memcpy(void *dst, const void *src, size_t n)` - copies **n** bytes from **src** block to **dst**block. Returns a pointer to **dst**. To copy data in overlapping address ranges use **ft_memmove**.
* `void *ft_memmove(void *dst, const void *src, size_t len)` - has the same function as ft_memcpy, but properly copy data in overlapping ranges of memory.
* `void *ft_memccpy(void *dst, const void *src, int c, size_t n)` - copies **n** bytes from **src** to **dst**. If the copy process will found (unsigned char)**c** byte, the recording will stop. Returns **NULL** if **c** byte was not discovered, otherwise returns a pointer to a byte in the space **dst** located after the copied **C* byte.
* `void *ft_memchr(const void *s, int c, size_t n)` - searches in **n** bytes starting with **s** (unsigned char)**c**. Returns a pointer to a byte **c** if it was found and returns **NULL** if **c** is not in the specified range.
* `int ft_memcmp(const void *s1, const void *s2, size_t n)` - compares **n** bytes between **s1** and **s2*. Returns 0 if memory ranges are the same and (unsigned char)s1 - (unsigned char)s2 if different bytes were encountered.

## String functions
A string is considered to be a sequence of characters ending with a zero character (null-terminator) - a sign of the end of the line.
* `char *ft_strnew(size_t size)` - returns a zeroed memory block of size **size + 1** (1 byte for a null-terminator). Returns **NULL** in case of error.
* `void ft_strclr(char *s)` - zero the string **s**.
* `void ft_strdel(char **as)` - frees the memory for the given pointer and resets it.
* `size_t ft_strlen(const char *s)` - returns the length of the string - the number of bytes to null-terminator.
* `char *ft_strdup(const char *s1)` - returns a copy of the string **s1** or **NULL** in case of an error.
* `char *ft_strcpy(char *dst, const char *src)` - copies the contents of **src** to **dst**. **dst** is expected to have sufficient memory allocated for **src**. Returns a pointer to **dst**.
* `char *ft_strncpy(char *dst, const char *src, size_t len)` - copies **len** characters from **src** to **dst**. If the string **src** shorter than **len** remainder **dst** is filled with null-terminators. Returns a pointer to **dst**.
* `char *ft_strcat(char *s1, const char *s2)` - adds the contents of **s2** to the end of **s1**. It is expected that sufficient memory is allocated for the string **s1**. Returns a pointer to **s1**.
* `char *ft_strncat(char *s1, const char *s2, size_t n)` - adds **n** characters of **s2** to the end of **s1** or less if **s2** is shorter. It is expected that sufficient memory is allocated for the string **s1**. Returns a pointer to **s1**.
* `size_t ft_strlcat(char *dst, const char *src, size_t size)` -
* `char *ft_strchr(const char *s, int c)` - searches for **(unsigned char)c** in the string **s** and returns a pointer to it or **NULL** if the character was not found.
* `char *ft_strrchr(const char *s, int c)` - works similar to **ft_strchr**, but it searches for a symbol with the end of the string to the beginning.
* `char *ft_strstr(const char *haystack, const char *needle)` - in the string **haystack** looks for a substring **needle** and returns a pointer to the beginning of the found match, otherwise **NULL**.
* `char *ft_strnstr(const char *haystack, const char *needle, size_t len)` - works similarly to **ft_strstr**, but is limited to **len** string characters **haystack**.
* `int ft_strcmp(const char *s1, const char *s2)` - compares the strings **s1** and **s2** and returns the difference between the character codes of the first mismatch. Returns 0 if the rows are the same.
* `int ft_strncmp(const char *s1, const char *s2, size_t n)` - works similarly to **ft_strcmp**, but does not compare more than **n** characters.
* `int ft_strequ(char const *s1, char const *s2)` - returns **one (1)** if * *s1** and **s2* are the same, otherwise returns **zero (0)**.
* `int ft_strnequ(char const *s1, char const *s2, size_t n)` - works similarly to **ft_strequ**, but compares no more than **n** characters.
* `char *ft_strsub(char const *s, unsigned int start, size_t len)` - copies the part of the string **s** beginning with **start-nd** character of length * *len** characters and returns a pointer to this copy. Returns **NULL** in case of error.
* `char *ft_strjoin(char const *s1, char const *s2)` - returns a pointer to a string that is the result of appending the string **s2** to the string **s1** or NULL if an error occurs.
* `char *ft_strtrim(char const *s)` - removes whitespace characters (space, \t, \n) from the beginning and end of **s** and returns a pointer to this modified copy. Returns **NULL** in case of error.
* `char **ft_strsplit(char const *s, char c)` - divides the string **s** by the delimiter character **c** into an array of strings and returns a pointer to its beginning. The last element of such an array is always **NULL**.
* `void ft_striter(char *s, void (*f)(char*))` - for each character in the string **s** applies the function **f** to which the pointer to this character is passed.
* `void ft_striteri(char *s, void (*f)(unsigned int, char *))` - it works similarly to **ft_striter**, but also passes the ordinal number of the character in the string to the function.
* `char *ft_strmap(char const *s, char (*f)(char))` - creates a new string by getting characters from the **f** function, which runs through all the characters in the original string.
* `char *ft_strmapi(char const *s, char (*f)(unsigned int, char))` - works similarly to **ft_strmap**, but **f** also gets the sequence number of the character in the original string.

## Output functions
This group of functions outputs data in their string representation. Functions with the postfix **_fd**  output data to the specified file descriptor, and functions without this postfix output data to the **standard output stream (fd = 1)**.
* `void ft_putchar(char c) / void ft_putchar_fd(char c, int fd)` - to output symbol.
* `void ft_putstr(char const *s) / void ft_putstr_fd(char const *s, int fd)` - to output string.
* `int ft_putstrn(char *str, int n) / int ft_putstrn_fd(int fd, char *str, int n)` - to output **n** characters of the string **str**. Exactly **n** characters will be printed, even if the length of the string is less than the specified number.
* `void ft_putendl(char const *s) / void ft_putendl_fd(char const *s, int fd)` - string output followed by line break (**\n**).
* `void ft_putnbr(int n) / void ft_putnbr_fd(int n, int fd)` - to output a number of type **int**.
* `void ft_setcolor(t_ccolor backg, t_ccolor foreg) / void ft_setcolor_fd(int fd, t_ccolor backg, t_ccolor foreg)` - change background and/or text colors. The ANSI escape codes are used for the change. _Some terminals may not support or not fully support these functions!_  

**Color table (t_ccolor):**
  - cc_current - current color(leave unchanged)
  - cc_default - default color
  - cc_black - black
  - cc_red - red
  - cc_green - green
  - cc_yellow - yellow
  - cc_blue - blue
  - cc_magenta - magenta
  - cc_cyan - cyan
  - cc_white - white

## Other functions
Functions not covered by any of the classifications.
* `int ft_atoi(const char *str)` - translates the string **str** to a number if possible. The number from the string is extracted according to the following rules:
1. White space characters are allowed before the number in the string. (The string " 52" is equivalent to the number 52).
1. Any other characters are allowed after the number. (The string "688ft32" is equivalent to 688).
* `char *ft_itoa(int n)` - translates a number of type int into a string. Returns NULL if memory allocation fails.
* `int ft_isalpha(int c)` - returns a nonzero value if **c** is an English alphabet character.
* `int ft_isdigit(int c)` - returns a nonzero value if **c** is a digit.
* `int ft_isalnum(int c)` - returns a nonzero value if **c** is an English alphabet character or a digit.
* `int ft_isascii(int c)` - returns a nonzero value if the * *c** code belongs to the ASCII character table.
* `int ft_isprint(int c)` - returns a nonzero value if **c** is printed.
* `int ft_isint(const char *str)` - returns one (1) if the given string is a number and can be correctly converted to a number by the **ft_atoi** function, otherwise returns zero (0).
