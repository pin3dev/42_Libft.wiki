# `ft_strlen`

> Mimics `strlen` funtion:  
Calculates the length of a string, i.e., the number of characters before the null terminator (`\0`).  
The null terminator is not included in the length.

#### Original Function:
| **Library**    | `<string.h>`                                                                                     |
|:---------------|:-------------------------------------------------------------------------------------------------|
| **Signature**  | `size_t strlen(const char *s);`                                                                  |
| **Parameters** | `s`: Pointer to the string whose length will be counted.                                         |
| **Return**     | The length of the string as a `size_t` value, excluding the null terminator (`\0`).              |
| **Manual**     | [strlen(3) - Linux Manual](https://man7.org/linux/man-pages/man3/strlen.3.html)                  |

#### **Usage Example:**

```c
size_t len = strlen("Hello, World!"); // Returns 13
size_t len_empty = strlen("");        // Returns 0
size_t len_null_char = strlen("\0");  // Returns 0
```

#### **Specifics:**

> No explicit check for `NULL` is made in the original function.

```c
char *str = NULL;
size_t len = strlen(str); // Undefined behavior
```

> No explicit check for the null terminator (`\0`) at the end of the buffer is made in the original function.

```c
char buffer[] = {'H', 'e', 'l', 'l', 'o'}; // Without '\0' at the end
size_t len = strlen(buffer); // Undefined behavior
```