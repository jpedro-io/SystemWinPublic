# INTERCALA — fusão linear de duas listas ordenadas


## O que a questão pede / ideia

Mantenha um ponteiro em cada lista. Compare os dados atuais e anexe o menor a uma lista nova. Avance apenas o ponteiro escolhido. Quando uma acabar, copie o restante da outra. Não ordenar novamente e não acessar uma lista encadeada repetidamente por índice.

## Código

> ⚠️ **ANTES DE USAR ESTE CÓDIGO**
> **Não esqueça de retirar os comentários didáticos do modelo**, inclusive `// 👉 TROQUE AQUI` e os avisos. Se forem exigidos comentários na resposta, escreva os seus, explicando a lógica que você compreendeu.
> **Adapte o exemplo à sua solução, não copie apenas os nomes do modelo.** Exemplos deste trecho: `resultado` → `resultadoFinal`; `a` → `noA`. Ao renomear, ajuste declarações e usos de forma consistente; a intenção é deixar a solução clara e refletir sua compreensão, não apenas fazer alterações superficiais.
> **Textos e outros detalhes:** mensagens e rótulos de apresentação podem ser personalizados quando o formato de saída for livre. Neste trecho, a mensagem `"Listas não podem ser null"` pode ser reescrita se o enunciado não fixar o texto da saída.
> **Preserve o contrato da questão:** não mude nomes de classes/métodos fornecidos, assinaturas exigidas, getters, retornos, chaves, posições, regras de comparação ou códigos como `"PRE"`, `"EM"` e `"POS"` sem adaptar corretamente toda a lógica. Os comentários de cada linha continuam mostrando as mudanças específicas permitidas pelo enunciado.

```java
// 👉 TROQUE AQUI: nome intercala e parâmetros devem coincidir com a assinatura pedida.
public static Lista<Integer> intercala(Lista<Integer> listaA, Lista<Integer> listaB) {
        if(listaA==null || listaB==null) throw new IllegalArgumentException("Listas não podem ser null");
        Lista<Integer> resultado=new Lista<>();
        Lista.No<Integer> a=listaA.inicio, b=listaB.inicio;
        while(a!=null && b!=null) {
            if(a.dado<=b.dado) { resultado.anexar(a.dado); a=a.proximo; }
            else { resultado.anexar(b.dado); b=b.proximo; }
        }
        while(a!=null) { resultado.anexar(a.dado); a=a.proximo; }
        while(b!=null) { resultado.anexar(b.dado); b=b.proximo; }
        return resultado; // O(n+m), entradas intactas; repetidos mantidos
    }
```

## Exemplo / passo a passo

| Entradas | Resultado |
|---|---|
| `[1,3,5]` e `[2,4]` | `[1,2,3,4,5]` |
| `[2,3]` e `[4,5,6]` | `[2,3,4,5,6]` |
| `[10,20,30]` e `[15]` | `[10,15,20,30]` |
| `[1,2,2]` e `[2,3]` | `[1,2,2,2,3]` |
| `[]` e `[2]` | `[2]` |

## Cuidados

- `anexar` deve ser O(1), com ponteiro de fim.
- Usar `obter(i)` percorrendo desde o começo a cada vez pode tornar a solução quadrática.
- `<=` escolhe A primeiro no empate (fusão estável entre as entradas).
- As listas de entrada permanecem intactas; nós do resultado são novos.
- Elementos null não fazem parte do contrato deste exemplo.

## Se a questão mudar

Getters do nó/lista diferentes: trocar acesso a `inicio`, `dado` e `proximo` pelos equivalentes. Se não houver acesso aos nós, use iteradores de avanço O(1), sem remover entradas.

## Custo

O(n+m) tempo; O(n+m) nós de resultado; O(1) auxiliares além do resultado.

## Base completa do exemplo (opcional)

O trecho principal acima mostra a lógica da operação. Se quiser testar sem nenhum arquivo de apoio, a implementação abaixo reúne a estrutura, os nós e os métodos auxiliares. Não é necessário copiar uma estrutura inteira se ela já foi fornecida pelo professor.

<details>
<summary>Abrir implementação completa e adaptável</summary>

> ⚠️ **ANTES DE USAR ESTE CÓDIGO**
> **Não esqueça de retirar os comentários didáticos do modelo**, inclusive `// 👉 TROQUE AQUI` e os avisos. Se forem exigidos comentários na resposta, escreva os seus, explicando a lógica que você compreendeu.
> **Adapte o exemplo à sua solução, não copie apenas os nomes do modelo.** Exemplos deste trecho: `resultado` → `resultadoFinal`; `n` → `noAtual`; `atual` → `contribuicaoAtual`. Ao renomear, ajuste declarações e usos de forma consistente; a intenção é deixar a solução clara e refletir sua compreensão, não apenas fazer alterações superficiais.
> **Textos e outros detalhes:** mensagens e rótulos de apresentação podem ser personalizados quando o formato de saída for livre. Neste trecho, a mensagem `"Listas não podem ser null"` pode ser reescrita se o enunciado não fixar o texto da saída.
> **Preserve o contrato da questão:** não mude nomes de classes/métodos fornecidos, assinaturas exigidas, getters, retornos, chaves, posições, regras de comparação ou códigos como `"PRE"`, `"EM"` e `"POS"` sem adaptar corretamente toda a lógica. Os comentários de cada linha continuam mostrando as mudanças específicas permitidas pelo enunciado.

```java
import java.util.*;
/** Fusão de duas listas previamente ordenadas, sem nova ordenação. */
// 👉 TROQUE AQUI: OperacoesListas é o nome da classe; use o da questão e ajuste também seus construtores.
public class OperacoesListas {
    // 👉 TROQUE AQUI: Lista é o nome da classe; use o da questão e ajuste também seus construtores.
    public static class Lista<T> implements Iterable<T> {
        // 👉 TROQUE AQUI: No é o nome da classe; use o da questão e ajuste também seus construtores.
        static class No<T> { T dado; No<T> anterior, proximo; No(T d) { dado=d; } }
        No<T> inicio, fim;
        // 👉 TROQUE AQUI: nome anexar e parâmetros devem coincidir com a assinatura pedida.
        public void anexar(T dado) {
            No<T> n=new No<>(dado); n.anterior=fim;
            if(fim==null) inicio=n; else fim.proximo=n;
            fim=n;
        }
        public Iterator<T> iterator() {
            return new Iterator<T>() {
                No<T> atual=inicio;
                // 👉 TROQUE AQUI: nome hasNext e parâmetros devem coincidir com a assinatura pedida.
                public boolean hasNext() { return atual!=null; }
                public T next() {
                    if(atual==null) throw new NoSuchElementException();
                    T x=atual.dado; atual=atual.proximo; return x;
                }
            };
        }
        public String toString() { List<T> r=new ArrayList<>(); for(T x:this) r.add(x); return r.toString(); }
    }
    // 👉 TROQUE AQUI: nome intercala e parâmetros devem coincidir com a assinatura pedida.
    public static Lista<Integer> intercala(Lista<Integer> listaA, Lista<Integer> listaB) {
        if(listaA==null || listaB==null) throw new IllegalArgumentException("Listas não podem ser null");
        Lista<Integer> resultado=new Lista<>();
        Lista.No<Integer> a=listaA.inicio, b=listaB.inicio;
        while(a!=null && b!=null) {
            if(a.dado<=b.dado) { resultado.anexar(a.dado); a=a.proximo; }
            else { resultado.anexar(b.dado); b=b.proximo; }
        }
        while(a!=null) { resultado.anexar(a.dado); a=a.proximo; }
        while(b!=null) { resultado.anexar(b.dado); b=b.proximo; }
        return resultado; // O(n+m), entradas intactas; repetidos mantidos
    }
}
```

</details>


## Onde adaptar para outra questão

| Ponto | O que trocar |
|---|---|
| Classe e construtor | Nome da estrutura ou da classe de operações fornecida |
| Nó | `NoTriplo`, `No` ou o nome do modelo do professor |
| Objeto/atributo da estrutura | `raiz`, `arvore`, `listaA`, `listaB` e os ponteiros usados no exemplo |
| Métodos e campos do nó | `dado`, `esquerda`, `direita`, `pai`, `proximo`, getters e setters |
| Regra | Chave, atributo, paridade, sentido da comparação, percurso ou condição do enunciado |
| Retorno | Mantenha exatamente o tipo pedido; não troque objeto por texto ou array sem adaptar a assinatura |

**Se `int` virar `Aluno`, `Produto` ou `Carro`:** não basta trocar o nome do tipo. Compare a chave ou atributo pedido, por exemplo `aluno.getMatricula()` ou `produto.getPreco()`. Para texto, use `equals`/`compareTo`, e não `<`, `>` ou `==` para conteúdo. Para dados comparáveis, use `Comparable` ou um `Comparator` adequado. Não troque o tipo dos contadores, alturas e posições, que continuam inteiros. Nas questões específicas de paridade, o dado precisa ser inteiro ou ter um atributo inteiro escolhido pelo enunciado.

## Convenções deste exemplo

As duas listas já estão ordenadas; o resultado é novo e mantém valores repetidos. Acesso ao próximo nó e anexação no fim devem custar O(1). Entradas vazias são aceitas; referências de lista null e elementos null não são entradas previstas para a fusão de inteiros.
