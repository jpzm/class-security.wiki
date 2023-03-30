Buffer Overflow
===============

Considere o programa em C escrito abaixo.

```c
#include <stdio.h>
#include <string.h>

void secret(void)
{
    printf("access granted!\n");
}

int main(int argc, char *argv[])
{
    char buffer[512];

    strcpy(buffer, argv[1]);
    printf("%s\n", buffer);

    return 0;
}
```

Verifica-se que a função `secret()` não é utilizada no código.
Nessa tarefa, será demonstrado como é possível executar essa
função explorando *buffer overflow* na variável `buffer`.

Para compilar o código, utilize as opções `-fno-stack-protector`
do compilador `gcc` (para desabilitar a verificação extra do
compilador para *buffer overflow*) e `-z execstack` para que o `gcc`
repasse para o *linker* `ld` a opção `execstack` (para definir que o
código objeto gerado possua um *stack* executável).

```shell
$ gcc -fno-stack-protector -z execstack example.c -o example
```