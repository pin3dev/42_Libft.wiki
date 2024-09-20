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

---

# `ft_strlcpy`

> Mimics `strlcpy` function:  
Copies a string from `src` to `dst`, ensuring that the destination buffer does not overflow.  
Guarantees that the result is null-terminated if `dstsize` is not 0.

#### Original Function:
| **Library**    | `<bsd/string.h>`                                                                                       |
|:---------------|:------------------------------------------------------------------------------------------------------|
| **Signature**  | `size_t strlcpy(char *dst, const char *src, size_t dstsize);`                                          |
| **Parameters** | `dst`: Pointer to the destination buffer.                                                              |
|                | `src`: Pointer to the source string to be copied.                                                      |
|                | `dstsize`: The size of the destination buffer.                                                         |
| **Return**     | The total length of the string it tried to create (length of `src`).                                   |
| **Manual**     | [strlcpy(3) - Linux Manual](https://linux.die.net/man/3/strlcpy)                                       |

#### **Usage Example:**

```c
char dest[10];
size_t len = strlcpy(dest, "Hello", sizeof(dest)); // Copies "Hello", len returns 5
```

#### **Specifics:**

> No explicit check for `NULL` pointers is made in the original function.

```c
char *src = NULL;
char dest[10];
size_t len = strlcpy(dest, src, sizeof(dest)); // Undefined behavior
```

> The destination buffer must be large enough to accommodate the null terminator.

```c
char dest[4];
size_t len = strlcpy(dest, "Hello", sizeof(dest)); // Copies "Hel", len returns 5, no room for '\0'
```

---

