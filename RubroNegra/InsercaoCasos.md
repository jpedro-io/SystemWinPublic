# RUBRO-NEGRA — tio vermelho / tio preto


## O que a questão pede / ideia

Pai preto: termine. Pai vermelho: observe o tio.

1. Tio vermelho: pai e tio pretos; avô vermelho; continuar a partir do avô.
2. Tio preto/null e zigue-zague: girar no pai para alinhar.
3. Tio preto/null e linha: pai preto, avô vermelho; girar no avô.
4. Espelhar tudo quando o pai estiver à direita. No fim, raiz preta.

## Código

> ⚠️ **ANTES DE USAR ESTE CÓDIGO**
> **Não esqueça de retirar os comentários didáticos do modelo**, inclusive `// 👉 TROQUE AQUI` e os avisos. Se forem exigidos comentários na resposta, escreva os seus, explicando a lógica que você compreendeu.
> **Adapte o exemplo à sua solução, não copie apenas os nomes do modelo.** Exemplos deste trecho: `z` → `noInserido`; `tio` → `noTio`. Ao renomear, ajuste declarações e usos de forma consistente; a intenção é deixar a solução clara e refletir sua compreensão, não apenas fazer alterações superficiais.
> **Textos e outros detalhes:** mensagens e rótulos de apresentação podem ser personalizados quando o formato de saída for livre. Se acrescentar mensagens próprias, escreva o texto com suas palavras, desde que a questão não exija uma saída literal.
> **Preserve o contrato da questão:** não mude nomes de classes/métodos fornecidos, assinaturas exigidas, getters, retornos, chaves, posições, regras de comparação ou códigos como `"PRE"`, `"EM"` e `"POS"` sem adaptar corretamente toda a lógica. Os comentários de cada linha continuam mostrando as mudanças específicas permitidas pelo enunciado.

```java
// 👉 TROQUE AQUI: nomes dos objetos, método e condição indicados pelo enunciado; não altere a lógica de ponteiros.
private void corrigir(No z) {
        while (z.pai != null && vermelho(z.pai)) {
            No p = z.pai, avo = p.pai;
            if (p == avo.e) {
                No tio = avo.d;
                if (vermelho(tio)) {
                    p.vermelho = false; tio.vermelho = false;
                    avo.vermelho = true; z = avo;
                } else {
                    if (z == p.d) { z = p; esquerda(z); }
                    z.pai.vermelho = false;
                    z.pai.pai.vermelho = true;
                    direita(z.pai.pai);
                }
            } else {
                No tio = avo.e;
                if (vermelho(tio)) {
                    p.vermelho = false; tio.vermelho = false;
                    avo.vermelho = true; z = avo;
                } else {
                    if (z == p.e) { z = p; direita(z); }
                    z.pai.vermelho = false;
                    z.pai.pai.vermelho = true;
                    esquerda(z.pai.pai);
                }
            }
        }
        raiz.vermelho = false;
    }
```

## Exemplo / passo a passo

`[30,20,10]`: linha EE, pai 20 vermelho e tio null/preto. Pintar 20 de preto, 30 de vermelho e girar à direita em 30 → 20(P), com 10(V) e 30(V).

## Cuidados

- Tio null é preto, não erro.
- Só rotação não basta: a troca de cores é parte da correção.
- As rotações privadas `esquerda/direita` estão na base completa abaixo e reconectam os pais.

## Se a questão mudar

Tio do lado oposto: aplicar o ramo espelhado, não inventar outro conjunto de regras.

## Custo

O(log n) por inserção; cada rotação O(1).

## Base completa do exemplo (opcional)

O trecho principal acima mostra a lógica da operação. Se quiser testar sem nenhum arquivo de apoio, a implementação abaixo reúne a estrutura, os nós e os métodos auxiliares. Não é necessário copiar uma estrutura inteira se ela já foi fornecida pelo professor.

<details>
<summary>Abrir implementação completa e adaptável</summary>

> ⚠️ **ANTES DE USAR ESTE CÓDIGO**
> **Não esqueça de retirar os comentários didáticos do modelo**, inclusive `// 👉 TROQUE AQUI` e os avisos. Se forem exigidos comentários na resposta, escreva os seus, explicando a lógica que você compreendeu.
> **Adapte o exemplo à sua solução, não copie apenas os nomes do modelo.** Exemplos deste trecho: `n` → `noAtual`; `valor` → `chaveInformada`; `z` → `noInserido`. Ao renomear, ajuste declarações e usos de forma consistente; a intenção é deixar a solução clara e refletir sua compreensão, não apenas fazer alterações superficiais.
> **Textos e outros detalhes:** mensagens e rótulos de apresentação podem ser personalizados quando o formato de saída for livre. Se acrescentar mensagens próprias, escreva o texto com suas palavras, desde que a questão não exija uma saída literal.
> **Preserve o contrato da questão:** não mude nomes de classes/métodos fornecidos, assinaturas exigidas, getters, retornos, chaves, posições, regras de comparação ou códigos como `"PRE"`, `"EM"` e `"POS"` sem adaptar corretamente toda a lógica. Os comentários de cada linha continuam mostrando as mudanças específicas permitidas pelo enunciado.

```java
import java.util.*;
/** Inserção rubro-negra clássica bottom-up (não é LLRB). Null é preto. */
// 👉 TROQUE AQUI: ArvoreRubroNegra é o nome da classe; use o da questão e ajuste também seus construtores.
public class ArvoreRubroNegra {
    // 👉 TROQUE AQUI: No é o nome da classe; use o da questão e ajuste também seus construtores.
    static class No {
        // 👉 TROQUE AQUI: dado guarda a chave inteira; para objetos, adapte tipo, construtor e comparação por atributo.
        int dado; boolean vermelho = true; No e, d, pai;
        No(int dado) { this.dado = dado; }
    }
    // 👉 TROQUE AQUI: raiz é o atributo da árvore; se o enunciado usar outro nome, adapte todas as referências.
    No raiz;
    static boolean vermelho(No n) { return n != null && n.vermelho; }
    private void esquerda(No b) {
        No c = b.d; b.d = c.e;
        if (c.e != null) c.e.pai = b;
        c.pai = b.pai;
        if (b.pai == null) raiz = c;
        else if (b == b.pai.e) b.pai.e = c;
        else b.pai.d = c;
        c.e = b; b.pai = c;
    }
    private void direita(No b) {
        No a = b.e; b.e = a.d;
        if (a.d != null) a.d.pai = b;
        a.pai = b.pai;
        if (b.pai == null) raiz = a;
        else if (b == b.pai.e) b.pai.e = a;
        else b.pai.d = a;
        a.d = b; b.pai = a;
    }
    // 👉 TROQUE AQUI: nome inserir e parâmetros devem coincidir com a assinatura pedida.
    public void inserir(int valor) {
        No pai = null, atual = raiz;
        while (atual != null) {
            pai = atual;
            if (valor == atual.dado) return;
            atual = valor < atual.dado ? atual.e : atual.d;
        }
        No z = new No(valor); z.pai = pai;
        if (pai == null) raiz = z;
        else if (valor < pai.dado) pai.e = z;
        else pai.d = z;
        corrigir(z);
    }
    private void corrigir(No z) {
        while (z.pai != null && vermelho(z.pai)) {
            No p = z.pai, avo = p.pai;
            if (p == avo.e) {
                No tio = avo.d;
                if (vermelho(tio)) {
                    p.vermelho = false; tio.vermelho = false;
                    avo.vermelho = true; z = avo;
                } else {
                    if (z == p.d) { z = p; esquerda(z); }
                    z.pai.vermelho = false;
                    z.pai.pai.vermelho = true;
                    direita(z.pai.pai);
                }
            } else {
                No tio = avo.e;
                if (vermelho(tio)) {
                    p.vermelho = false; tio.vermelho = false;
                    avo.vermelho = true; z = avo;
                } else {
                    if (z == p.e) { z = p; direita(z); }
                    z.pai.vermelho = false;
                    z.pai.pai.vermelho = true;
                    esquerda(z.pai.pai);
                }
            }
        }
        raiz.vermelho = false;
    }
    public String desenhar() { StringBuilder s = new StringBuilder(); desenhar(raiz,"","raiz",s); return s.toString(); }
    private void desenhar(No n, String prefixo, String lado, StringBuilder s) {
        if (n == null) return;
        s.append(prefixo).append(lado).append(": ").append(n.dado).append(n.vermelho ? "(V)" : "(P)").append('\n');
        desenhar(n.e,prefixo+"  ","E",s); desenhar(n.d,prefixo+"  ","D",s);
    }
    // 👉 TROQUE AQUI: nome emOrdem e parâmetros devem coincidir com a assinatura pedida.
    public List<Integer> emOrdem() { List<Integer> r=new ArrayList<>(); em(raiz,r); return r; }
    private void em(No n,List<Integer> r) { if(n!=null) { em(n.e,r); r.add(n.dado); em(n.d,r); } }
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

Rubro-negra clássica bottom-up (não LLRB): novo nó vermelho, null/NIL preto e raiz preta. Algoritmos de inserção diferentes podem gerar outro desenho válido; use a convenção de sala.
