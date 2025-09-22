# Exercícios – Capítulo 9: Subprogramas

## Exercício 1 – Passagem de Parâmetros por Valor e por Referência
Considere o seguinte pseudocódigo de uma função que tenta dobrar o valor de um número:

```text
procedure dobrar(x)
    x := x * 2
end
```

1. Implemente esse subprograma em **C** duas vezes:
   - A primeira versão recebendo o parâmetro **por valor**.
   - A segunda versão recebendo o parâmetro **por referência** (usando ponteiros).

2. Escreva um programa principal que:
   - Crie uma variável inteira com valor inicial 10.
   - Chame a função `dobrar` por valor e exiba o resultado.
   - Chame a função `dobrar` por referência e exiba o resultado.

**Questões:**
- Qual a diferença observada entre as duas versões?
- Por que o valor da variável só se altera na versão por referência?
- Relacione essa diferença com as estratégias de passagem de parâmetros discutidas no Capítulo 9.
#include <stdio.h>
1.
void dobrar_valor(int x) {
    x = x * 2;
    printf("Dentro da funcao (por valor): %d\n", x);
}

void dobrar_referencia(int *x) {
    *x = (*x) * 2;
    printf("Dentro da funcao (por referencia): %d\n", *x);
}

int main() {
    int num = 10;
    printf("Valor inicial: %d\n", num);

    dobrar_valor(num);
    printf("Depois da chamada por valor: %d\n", num);

    dobrar_referencia(&num);
    printf("Depois da chamada por referencia: %d\n", num);

    return 0;
}
Quando é por valor a varaivel não muda fora da função.
Quando é por referencia ela se altera, pois a função recebe o endereço de memória da variável original e modifica diretamente esse espaço na memória.
A passagem por valor é mais segura por que ela não muda o que tem no argumento original, bem util quando queremos que os dados se mantenham intactos.
Na passagem por referência é eficiente em alguns casos que não tenha copia de estruturas muito grandes, pois permite a modificação direta dos valores do chamador, exige mais cuidado ao ser usada.

---

## Exercício 2 – Corrotinas em GoLang (primeiro contato)
As **corrotinas** permitem a execução concorrente de rotinas dentro de um programa. Em Go, isso é feito com a palavra-chave `go`.

1. Crie um arquivo chamado `main.go`.
2. Implemente o seguinte programa simples:

```go
package main

import (
    "fmt"
    "time"
)

func escrever(texto string) {
    for i := 0; i < 5; i++ {
        fmt.Println(texto, i)
        time.Sleep(time.Millisecond * 500)
    }
}

func main() {
    go escrever("Corrotina")  // executa em paralelo
    escrever("Função normal") // executa no fluxo principal
}
```

3. Compile e execute o programa com:
   ```bash
   go run main.go
   ```

**Questões:**
- O que acontece com a ordem das mensagens exibidas?
- Por que as mensagens da corrotina e da função normal se intercalam?
- Relacione esse comportamento com a definição de **corrotinas** estudada no Capítulo 9.
1.As mensagens apareceem de forma intercalada sem uma ordem fixa, porque ambas são executadas de forma concorrentes.

2.O comando go escrever("Corrotina") cria uma goroutine, ou seja, uma rotina que roda de forma independente do fluxo principal.
O sistema do Go alterna entre a execução da corrotina e da função normal.
Como ambas utilizam o time.Sleep, o processador acaba aproveitando para trocar a execução entre elas, resultando em mensagens alternadas.

3.As corrotinas permitem que diferentes partes de um programa sejam executadas de forma quase simultânea, elas não precisam criar processos separados.Alem disso elas são mais leves que as threads tradicionais.Elas são duas rotinas independentes cooperando na execução, simulando concorrência dentro do mesmo programa.