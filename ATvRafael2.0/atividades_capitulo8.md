# Atividades para Casa – Capítulo 8

## Atividade 1 – Reescrevendo código sem `goto`
Você recebeu o seguinte pseudocódigo, escrito de forma semelhante ao estilo das primeiras versões do Fortran, utilizando `goto`:

```text
i := 1
goto check

loop:
    print(i)
    i := i + 1

check:
    if (i <= 10) then
        goto loop
```

**Tarefas:**
1. Reescreva o código acima utilizando um laço de repetição pré-teste (`while`) em uma linguagem de sua escolha (C, Java, Python, etc.).
2. Reescreva novamente utilizando um laço de repetição controlado por contador (`for`).
3. Compare os três códigos (original com `goto`, versão com `while` e versão com `for`) e escreva um pequeno parágrafo discutindo qual forma é mais legível e por quê.

void while() {
    int i = 1;
    while (i <= 10) {
        printf("%d\n", i);
        i++;
    }
}

void for() {
    for (int i = 1; i <= 10; i++) {
        printf("%d\n", i);
    }
}
Comparando as tres formas de escrever o codigo a versão com o for se torna a melhor escolha para esse tipo de repetição pois o laço é controlado por contador que expressa claramente a sua intenção.
---

## Atividade 2 – Seleção múltipla em diferentes linguagens
Muitos programas oferecem menus interativos. Suponha que você precisa implementar um menu com as seguintes opções:

1. Calcular o quadrado de um número.
2. Calcular o fatorial de um número.
3. Sair do programa.

**Tarefas:**
1. Implemente esse menu em **C** utilizando `switch/case`.
2. Implemente o mesmo menu em **Python**, utilizando apenas `if/elif/else`.
3. Execute os dois programas e compare as soluções em relação à clareza e quantidade de código.
4. Escreva um comentário final destacando em qual linguagem foi mais simples de implementar e justificar o motivo.
#include <stdio.h>

"EM C"
int fatorial(int n) {
    int fat = 1;
    for (int i = 1; i <= n; i++) {
        fat *= i;
    }
    return fat;
}

int main() {
    int opcao, numero;

    do {
        printf("\n======= MENU =======\n");
        printf("1. Calcular o quadrado de um numero\n");
        printf("2. Calcular o fatorial de um numero\n");
        printf("3. Sair\n");
        printf("Escolha uma opcao: ");
        scanf("%d", &opcao);

        switch (opcao) {
            case 1:
                printf("Digite um numero: ");
                scanf("%d", &numero);
                printf("Quadrado de %d = %d\n", numero, numero * numero);
                break;
            case 2:
                printf("Digite um numero: ");
                scanf("%d", &numero);
                printf("Fatorial de %d = %d\n", numero, fatorial(numero));
                break;
            case 3:
                printf("Saindo do programa...\n");
                break;
            default:
                printf("Opcao invalida! Tente novamente.\n");
        }
    } while (opcao != 3);

    return 0;
}

"EM PYTHON"
def fatorial(n):
    fat = 1
    for i in range(1, n + 1):
        fat *= i
    return fat

opcao = 0
while opcao != 3:
    print("\n======== MENU ========")
    print("1. Calcular o quadrado de um numero")
    print("2. Calcular o fatorial de um numero")
    print("3. Sair")
    opcao = int(input("Escolha uma opcao: "))

    if opcao == 1:
        numero = int(input("Digite um numero: "))
        print(f"Quadrado de {numero} = {numero * numero}")
    elif opcao == 2:
        numero = int(input("Digite um numero: "))
        print(f"Fatorial de {numero} = {fatorial(numero)}")
    elif opcao == 3:
        print("Saindo do programa...")
    else:
        print("Opcao invalida! Tente novamente.")
Eu achei que em C é mais extenso por conta dos scanf, fora a necessidade de declaração de variaveis e o break nos casos, porem o switch organiza bem as opções para o usuario.
Em python ja achei mais curto e claro pois a sintaxe ajuda nisso sem precisar declarar os tipos.
---

## Atividade 3 – Explorando alternativas ao `goto`
Historicamente, o `goto` foi usado para resolver diferentes tipos de desvio. Hoje, a maioria das linguagens fornece alternativas como `break`, `continue` e `return`.

**Tarefas:**
1. Escreva um programa que percorra uma lista de números inteiros e:
   - Pare imediatamente a execução ao encontrar o número 0 (`break`).
   - Pule os números negativos sem processá-los (`continue`).
   - Retorne o dobro do primeiro número par encontrado (`return`).
2. Comente sobre como seria a implementação desse mesmo programa utilizando apenas `goto` e rótulos, destacando as vantagens da abordagem moderna.

def processar_lista(numeros):
    for n in numeros:
        if n == 0:
            print("O Zero foi encontrado, encerrando execução.")
            break
        if n < 0:
            continue
        if n % 2 == 0:
            return n * 2
    return None  

lista = [5, -3, 7, 9, -2, 4, 8, 0, 10]
resultado = processar_lista(lista)

print("Resultado:", resultado)

Se fossemos usar o goto seria necessarios criar rotulos e redirecionar fluxos de forma manual, fazer isso deixaria o codigo muito mais complexo e verboso, dificultando o acompanhamento do que está acontecendo.