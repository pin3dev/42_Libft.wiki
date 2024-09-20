### Função: `ft_strlen`

> Calcula o comprimento de uma string, ou seja, o número de caracteres que precedem o caractere nulo (`\0`).  
Não inclui o caractere nulo no comprimento.

| **Biblioteca** | `<string.h>`                                                                                   |
|----------------|------------------------------------------------------------------------------------------------|
| **Assinatura** | `size_t strlen(const char *s);`                                                                |
| **Parâmetros** | `s`: Ponteiro para a string cujo comprimento será contado.                                     |
| **Retorno**    | O comprimento da string como um valor do tipo `size_t`, excluindo o caractere nulo (`\0`).     |
| **Manual**     | [strlen(3) - Linux Manual](https://man7.org/linux/man-pages/man3/strlen.3.html)                |

#### **Exemplo de Uso:**

```c
size_t len = strlen("Hello, World!"); // Retorna 13
size_t len_empty = strlen("");        // Retorna 0
size_t len_null_char = strlen("\0");  // Retorna 0
```

#### **Especificidades:**

>  Nenhuma verificação explícita para `NULL` é feita na função original, o que pode causar comportamento indefinido,  
aka. falhas de segmentação ou outros erros de memória.

```c
char *str = NULL;
size_t len = strlen(str); // Possivel falha de segmentação
```
---
