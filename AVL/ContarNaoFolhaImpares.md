# CONTAR NÓS NÃO FOLHA ÍMPARES


## O que a questão pede / ideia

Um nó não folha tem **pelo menos um filho**. Conte apenas quando essa condição E a condição de paridade forem verdadeiras. Visite raiz, esquerda, direita recursivamente, sem alterar a árvore.

## Código

> ⚠️ **ANTES DE USAR ESTE CÓDIGO**
> **Não esqueça de retirar os comentários didáticos do modelo**, inclusive `// 👉 TROQUE AQUI` e os avisos. Se forem exigidos comentários na resposta, escreva os seus, explicando a lógica que você compreendeu.
> **Adapte o exemplo à sua solução, não copie apenas os nomes do modelo.** Exemplos deste trecho: `no` → `noAtual`; `atual` → `contribuicaoAtual`. Ao renomear, ajuste declarações e usos de forma consistente; a intenção é deixar a solução clara e refletir sua compreensão, não apenas fazer alterações superficiais.
> **Textos e outros detalhes:** mensagens e rótulos de apresentação podem ser personalizados quando o formato de saída for livre. Se acrescentar mensagens próprias, escreva o texto com suas palavras, desde que a questão não exija uma saída literal.
> **Preserve o contrato da questão:** não mude nomes de classes/métodos fornecidos, assinaturas exigidas, getters, retornos, chaves, posições, regras de comparação ou códigos como `"PRE"`, `"EM"` e `"POS"` sem adaptar corretamente toda a lógica. Os comentários de cada linha continuam mostrando as mudanças específicas permitidas pelo enunciado.

```java
// 👉 TROQUE AQUI: ArvoreAVL é o nome da classe; use o da questão e ajuste também seus construtores.
public class ArvoreAVL {
    // 👉 TROQUE AQUI: NoTriplo é o nome da classe; use o da questão e ajuste também seus construtores.
    public static class NoTriplo {
        // 👉 TROQUE AQUI: dado guarda a chave inteira; para objetos, adapte tipo, construtor e comparação por atributo.
        int dado; NoTriplo esquerda,direita;
        public NoTriplo(int d) { dado=d; }
    }
    // 👉 TROQUE AQUI: raiz é o atributo da árvore; se o enunciado usar outro nome, adapte todas as referências.
    public NoTriplo raiz;
    // 👉 TROQUE AQUI: nome contarNaoFolhaImpares e parâmetros devem coincidir com a assinatura pedida.
    public int contarNaoFolhaImpares() { return contar(raiz); }
    private int contar(NoTriplo no) {
        if(no==null) return 0;
        // 👉 TROQUE AQUI: folha/não folha é o critério estrutural; "||" aceita nó com apenas um filho.
        boolean naoFolha=no.esquerda!=null || no.direita!=null;
        // 👉 TROQUE AQUI: regra da contagem (par: % 2 == 0; ímpar: % 2 != 0; outro atributo: use seu getter).
        int atual=naoFolha && no.dado%2 != 0 ? 1 : 0;
        int esquerda=contar(no.esquerda);
        int direita=contar(no.direita);
        return atual+esquerda+direita;
    }

}
```

## Exemplo / passo a passo

| Pré-ordem da árvore dada | Contagem |
|---|---:|
| `[4,2,1,3,6,5,7]` | 0 |
| `[10,7,3,19,12]` | 2 |
| `[5,3,2,4,7,6,8]` | 3 |

No exemplo com PRE `[10,7,3,19,12]`, os internos são 10, 7 e 19. Logo, há 1 interno par e 2 ímpares.

## Cuidados

- Não folha usa `||`, não `&&`: um único filho já basta.
- Para ímpares, use `% 2 != 0`; `% 2 == 1` erra para inteiros negativos.
- A contagem não pede inserir, remover nem rebalancear.
- O método público sem parâmetro chama um auxiliar que recebe o nó.

## Se a questão mudar

- Contar folhas: ambos os filhos devem ser null.
- Contar todos que atendem à paridade: retirar a condição `naoFolha`.
- Maior que limite: trocar apenas a condição do dado.

## Custo

O(n) tempo; O(h) memória da recursão.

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

AVL: altura(null) = −1 e altura(folha) = 0; FB = altura(esquerda) − altura(direita). Se o nó tiver pai, mantenha as referências após a rotação. Se não tiver, quem chama deve religar a raiz retornada. Na remoção, rebalanceie até a raiz.
