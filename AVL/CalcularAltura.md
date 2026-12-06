# CALCULARALTURA — null = −1; folha = 0


## O que a questão pede / ideia

Altura é o número de arestas no caminho mais longo até uma folha. Caso base null retorna −1. Nó existente retorna 1 + máximo das alturas dos filhos.

## Código

> ⚠️ **ANTES DE USAR ESTE CÓDIGO**
> **Não esqueça de retirar os comentários didáticos do modelo**, inclusive `// 👉 TROQUE AQUI` e os avisos. Se forem exigidos comentários na resposta, escreva os seus, explicando a lógica que você compreendeu.
> **Adapte o exemplo à sua solução, não copie apenas os nomes do modelo.** Quando houver variáveis auxiliares, escolha nomes descritivos próprios e atualize todas as referências. Ao renomear, ajuste declarações e usos de forma consistente; a intenção é deixar a solução clara e refletir sua compreensão, não apenas fazer alterações superficiais.
> **Textos e outros detalhes:** mensagens e rótulos de apresentação podem ser personalizados quando o formato de saída for livre. Se acrescentar mensagens próprias, escreva o texto com suas palavras, desde que a questão não exija uma saída literal.
> **Preserve o contrato da questão:** não mude nomes de classes/métodos fornecidos, assinaturas exigidas, getters, retornos, chaves, posições, regras de comparação ou códigos como `"PRE"`, `"EM"` e `"POS"` sem adaptar corretamente toda a lógica. Os comentários de cada linha continuam mostrando as mudanças específicas permitidas pelo enunciado.

```java
// 👉 TROQUE AQUI: ArvoreAVL é o nome da classe; use o da questão e ajuste também seus construtores.
public class ArvoreAVL {
    // 👉 TROQUE AQUI: NoTriplo é o nome da classe; use o da questão e ajuste também seus construtores.
    public static class NoTriplo {
        NoTriplo esquerda,direita;
        public NoTriplo getEsquerda() { return esquerda; }
        public NoTriplo getDireita() { return direita; }
    }
    // 👉 TROQUE AQUI: nome calcularAltura e parâmetros devem coincidir com a assinatura pedida.
    public static int calcularAltura(NoTriplo raiz) {
        if(raiz==null) return -1;
        return 1+Math.max(calcularAltura(raiz.getEsquerda()),calcularAltura(raiz.getDireita()));
    }
    
}
```

## Exemplo / passo a passo

| Árvore | Altura |
|---|---:|
| null | −1 |
| só raiz | 0 |
| raiz com uma folha | 1 |
| caminho mais longo com 4 nós | 3 |

## Cuidados

- Não devolver 0 para null: isso faria a folha ter altura 1.
- Não somar alturas dos filhos, nem usar mínimo.
- Este cálculo percorre os nós e não depende do campo de altura estar atualizado.

## Se a questão mudar

Se usar getters: `raiz.getEsquerda()` e `raiz.getDireita()`. Se outra prova definir altura em número de nós, a base será diferente — aqui a convenção é altura em arestas.

## Custo

O(n) tempo; O(h) recursão. Em AVL h=O(log n).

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
