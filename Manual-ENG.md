# Welcome to the Libft wiki!

## Функции работы с памятью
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

## Функции работы со строками
Строкой принято считать последовательность символов оканчивающуюся нулевым символом (нуль-терминатором) - признаком конца строки.
* `char *ft_strnew(size_t size)` - возвращает зануленный блок памяти размера **size + 1** (1 байт для нуль-терминатора). Возвращает **NULL** в случае ошибки.
* `void ft_strclr(char *s)` - зануляет строку **s**.
* `void ft_strdel(char **as)` - освобождает память по переданному указателю и зануляет его.
* `size_t ft_strlen(const char *s)` - возвращает длину строки - количество байт до нуль-терминатора.
* `char *ft_strdup(const char *s1)` - возвращает копию строки **s1** или **NULL** в случае ошибки.
* `char *ft_strcpy(char *dst, const char *src)` - копирует содержимое строки **src** в **dst**. Ожидается, что в dst выделено достаточно памяти для **src**. Возвращает указатель на **dst**.
* `char *ft_strncpy(char *dst, const char *src, size_t len)` - копирует **len** символов из **src** в **dst**. Если строка **src** короче **len** оставшаяся часть **dst** будет заполнена нуль-терминаторами. Возвращает указатель на **dst**.
* `char *ft_strcat(char *s1, const char *s2)` - добавляет содержимое строки **s2** в конец строки **s1**. Ожидается, что под строку **s1** выделено достаточно памяти. Возвращает указатель на **s1**.
* `char *ft_strncat(char *s1, const char *s2, size_t n)` - добавляет **n** символов строки **s2** в конец строки **s1** или меньше, если **s2** короче. Ожидается, что под строку **s1** выделено достаточно памяти. Возвращает указатель на **s1**.
* `size_t ft_strlcat(char *dst, const char *src, size_t size)` -
* `char *ft_strchr(const char *s, int c)` - ищет **(unsigned char)c** в строке **s** и возвращает указатель на него или **NULL**, если данный символ не был найден.
* `char *ft_strrchr(const char *s, int c)` - работает аналогично **ft_strchr**, но осуществляет поиск символа с конца строки в начало.
* `char *ft_strstr(const char *haystack, const char *needle)` - в строке **haystack** ищет подстроку **needle** и возвращает указатель на начало найденного совпадения, иначе **NULL**.
* `char *ft_strnstr(const char *haystack, const char *needle, size_t len)` - работает аналогично **ft_strstr**, но ограничивается **len** символами строки **haystack**.
* `int ft_strcmp(const char *s1, const char *s2)` - сравнивает строки **s1** и **s2** и возвращает разность кодов символов первого несовпадения. Вернёт NULL, если строки одинаковы.
* `int ft_strncmp(const char *s1, const char *s2, size_t n)` - работает аналогично **ft_strcmp**, но не сравнивает более **n** символов.
* `int ft_strequ(char const *s1, char const *s2)` - возвращает **единицу (1)** если строки **s1** и **s2** одинаковы, иначе возвращает **ноль (0)**.
* `int ft_strnequ(char const *s1, char const *s2, size_t n)` - работает аналогично **ft_strequ**, но сравнивает не более **n** символов.
* `char *ft_strsub(char const *s, unsigned int start, size_t len)` - копирует часть строки **s** начинающуюся с **start-ого** символа длиною в **len** символов и возвращает указатель на эту копию. Возвращает **NULL** в случае ошибки.
* `char *ft_strjoin(char const *s1, char const *s2)` - возвращает указатель на строку являющуюся результатом присоединения строки **s2** к строке **s1** или NULL в случае ошибки.
* `char *ft_strtrim(char const *s)` - удаляет пробельные символы (пробел, \t, \n) из начала и конца строки **s** и возвращает указатель на эту измененную копию. Возвращает **NULL** в случае ошибки.
* `char **ft_strsplit(char const *s, char c)` - делит строку **s** по символу-разделителю **c** на массив строк и возвращает указатель на его начало. Последним элементом такого массива всегда является **NULL**.
* `void ft_striter(char *s, void (*f)(char*))` - для каждого символа в строке **s** применяет функцию **f** в которую передается указатель на данный символ.
* `void ft_striteri(char *s, void (*f)(unsigned int, char *))` - работает аналогично **ft_striter**, но передает в функцию также порядковый номер символа в строке.
* `char *ft_strmap(char const *s, char (*f)(char))` - составляет новую строку путем получения символов от функции **f**, которая проходит по всем символам исходной строки.
* `char *ft_strmapi(char const *s, char (*f)(unsigned int, char))` - работает аналогично **ft_strmap**, но функция-обработчик также получает порядковый номер символа в исходной строке.

## Функции вывода
Данная группа функций осуществляет вывод данных в их строковом представлении. Функции с постфиксом **_fd** выводят данные в указанный файловый дескриптор, а функции без данного постфикса выводят данный в **стандартный поток вывода (fd = 1)**.
* `void ft_putchar(char c) / void ft_putchar_fd(char c, int fd)` - вывод символа.
* `void ft_putstr(char const *s) / void ft_putstr_fd(char const *s, int fd)` - вывод строки.
* `int ft_putstrn(char *str, int n) / int ft_putstrn_fd(int fd, char *str, int n)` - вывод **n** символов строки **str**. _Ровно **n** символов будет выведено, даже в том случае, если длина строки меньше указанного числа_.
* `void ft_putendl(char const *s) / void ft_putendl_fd(char const *s, int fd)` - вывод строки с последующим переносом строки (**\n**).
* `void ft_putnbr(int n) / void ft_putnbr_fd(int n, int fd)` - вывод числа типа **int**.
* `void ft_setcolor(t_ccolor backg, t_ccolor foreg) / void ft_setcolor_fd(int fd, t_ccolor backg, t_ccolor foreg)` - изменение цветов фона и/или текста. Для изменения используются управляющие последовательности ANSI. _Некоторые терминалы могут не поддерживать или поддерживать не полностью функционал данных функций!_  

**Таблица цветов (t_ccolor):**
  - cc_current - текущий цвет (оставить без изменения)
  - cc_default - цвет по умолчанию
  - cc_black - чёрный
  - cc_red - красный
  - cc_green - зеленый
  - cc_yellow - желтый
  - cc_blue - синий
  - cc_magenta - пурпурный
  - cc_cyan - сине-зелёный
  - cc_white - белый

## Прочие функции
Функции не попавшие под какую-либо из классификаций.
* `int ft_atoi(const char *str)` - переводит строку **str** в число, если возможно. Число из строки извлекается с учётом следующих правил:
1. Перед числом в строке допускаются пробельные символы. (Строка " 52" эквивалентна числу 52).
1. После числа допускаются любые другие символы. (Строка "688ft32" эквивалентна числу 688).
* `char *ft_itoa(int n)` - переводит число типа int в строку. Возвращает NULL в случае ошибки выделения памяти.
* `int ft_isalpha(int c)` - возвращает ненулевое значение, если символ **c** является символом английского алфавита.
* `int ft_isdigit(int c)` - возвращает ненулевое значение, если символ **c** является цифрой.
* `int ft_isalnum(int c)` - возвращает ненулевое значение, если символ **c** является символом английского алфавита или цифрой.
* `int ft_isascii(int c)` - возвращает ненулевое значение, если код **c** принадлежит к ASCII таблице символов.
* `int ft_isprint(int c)` - возвращает ненулевое значение, если символ **c** является печатным.
* `int ft_isint(const char *str)` - возвращает единицу (1), если переданная строка является числом и может быть корректно конвертирована в число функцией **ft_atoi**, иначе возвращает ноль (0).
