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

```console
$ gcc -fno-stack-protector -z execstack example.c -o example
```

O código objeto compilado deve receber uma *string* como argumento
via terminal e, utilização da função `strcpy()` copiar essa
*string* na posição de memória associada à variável `buffer`.
Após isso, o conteúdo em `buffer` é apresentado no terminal pela
função `printf()`.

```console
$ ./example my-content-by-argument
my-content-by-argument
```

Como no código não há limitação da quantidade de caracteres que
podem ser copiados para `buffer`, é possível criar uma *string*
grande o suficiente para escrever nas posições de memória além
dos 512 bytes associados à variável.

Dessa forma, é possível tentar sobrescrever o registrador de
instrução que fica nas posições de memória mais altas da memória
do programa.
Utilizando alguma linguagem de *script* para gerar *strings* do
tamanho desejado pode ajudar a descobrir o tamanho necessário para
que esse registrador seja alterado.

Abaixo é demonstrado como utilizar o `python` para criar uma
*string* de A's de tamanho 70.

```console
$ ./example $(python -c "print('A' * 70)")
AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA
```
Para descobrir qual o valor correto, deve-se aumentar o tamanho até
que occorra uma falha de segmentação (*Segmentation fault*).
