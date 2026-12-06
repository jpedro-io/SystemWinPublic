# PRÉ, EM e PÓS-ORDEM — não trocar a posição da raiz


## O que a questão pede / ideia

Mantenha sempre esquerda antes de direita. Só muda a hora de processar a raiz:

| Percurso | Ordem |
|---|---|
| PRE | raiz → esquerda → direita |
| EM | esquerda → raiz → direita |
| POS | esquerda → direita → raiz |

## Código

> ⚠️ **ANTES DE USAR ESTE CÓDIGO**
> **Não esqueça de retirar os comentários didáticos do modelo**, inclusive `// 👉 TROQUE AQUI` e os avisos. Se forem exigidos comentários na resposta, escreva os seus, explicando a lógica que você compreendeu.
> **Adapte o exemplo à sua solução, não copie apenas os nomes do modelo.** Exemplos deste trecho: `saida` → `valoresVisitados`; `n` → `noAtual`. Ao renomear, ajuste declarações e usos de forma consistente; a intenção é deixar a solução clara e refletir sua compreensão, não apenas fazer alterações superficiais.
> **Textos e outros detalhes:** mensagens e rótulos de apresentação podem ser personalizados quando o formato de saída for livre. Neste trecho, a mensagem `"Use PRE, EM ou POS"` pode ser reescrita se o enunciado não fixar o texto da saída.
> **Preserve o contrato da questão:** não mude nomes de classes/métodos fornecidos, assinaturas exigidas, getters, retornos, chaves, posições, regras de comparação ou códigos como `"PRE"`, `"EM"` e `"POS"` sem adaptar corretamente toda a lógica. Os comentários de cada linha continuam mostrando as mudanças específicas permitidas pelo enunciado.

```java
// 👉 TROQUE AQUI: nome percurso e parâmetros devem coincidir com a assinatura pedida.
public static List<Integer> percurso(NoTriplo raiz, String ordem) {
        if (!ordem.equals("PRE") && !ordem.equals("EM") && !ordem.equals("POS"))
            throw new IllegalArgumentException("Use PRE, EM ou POS");
        List<Integer> saida = new ArrayList<>(); visitar(raiz, ordem, saida); return saida;
    }
private static void visitar(NoTriplo n, String ordem, List<Integer> saida) {
        if (n == null) return;
        if (ordem.equals("PRE")) saida.add(n.dado);
        visitar(n.esquerda, ordem, saida);
        if (ordem.equals("EM")) saida.add(n.dado);
        visitar(n.direita, ordem, saida);
        if (ordem.equals("POS")) saida.add(n.dado);
    }
```

## Exemplo / passo a passo

Na árvore `[30,10,40,20]`: PRE `[30,10,20,40]`; EM `[10,20,30,40]`; POS `[20,10,40,30]`.

## Cuidados

- Raiz é primeira na PRE e última na POS.
- EM de uma ABB válida sai ordenada, mas isso não permite confundir EM com PRE/POS.
- Não imprimir null. Lista não é uma travessia em largura.

## Se a questão mudar

Para retornar só o k-ésimo: obtenha o percurso correto e consulte `get(k-1)`; se exigirem economia de memória, faça visita com contador e parada antecipada.

## Custo

O(n) tempo; saída O(n) e recursão O(h).

## Base completa do exemplo (opcional)

O trecho principal acima mostra a lógica da operação. Se quiser testar sem nenhum arquivo de apoio, a implementação abaixo reúne a estrutura, os nós e os métodos auxiliares. Não é necessário copiar uma estrutura inteira se ela já foi fornecida pelo professor.

<details>
<summary>Abrir implementação completa e adaptável</summary>

> ⚠️ **ANTES DE USAR ESTE CÓDIGO**
> **Não esqueça de retirar os comentários didáticos do modelo**, inclusive `// 👉 TROQUE AQUI` e os avisos. Se forem exigidos comentários na resposta, escreva os seus, explicando a lógica que você compreendeu.
> **Adapte o exemplo à sua solução, não copie apenas os nomes do modelo.** Exemplos deste trecho: `saida` → `valoresVisitados`; `substituto` → `noSubstituto`; `no` → `noAtual`. Ao renomear, ajuste declarações e usos de forma consistente; a intenção é deixar a solução clara e refletir sua compreensão, não apenas fazer alterações superficiais.
> **Textos e outros detalhes:** mensagens e rótulos de apresentação podem ser personalizados quando o formato de saída for livre. Neste trecho, a mensagem `"Use PRE, EM ou POS"` pode ser reescrita se o enunciado não fixar o texto da saída.
> **Preserve o contrato da questão:** não mude nomes de classes/métodos fornecidos, assinaturas exigidas, getters, retornos, chaves, posições, regras de comparação ou códigos como `"PRE"`, `"EM"` e `"POS"` sem adaptar corretamente toda a lógica. Os comentários de cada linha continuam mostrando as mudanças específicas permitidas pelo enunciado.

```java
import java.util.*;
/** ABB sem balanceamento. Repetidos são ignorados; dados das provas são distintos. */
// 👉 TROQUE AQUI: ArvoreABB é o nome da classe; use o da questão e ajuste também seus construtores.
public class ArvoreABB {
    // 👉 TROQUE AQUI: raiz é o atributo da árvore; se o enunciado usar outro nome, adapte todas as referências.
    public NoTriplo raiz;
    // 👉 TROQUE AQUI: nome inserir e parâmetros devem coincidir com a assinatura pedida.
    public void inserir(int valor) { raiz = inserir(raiz, null, valor); }
    private NoTriplo inserir(NoTriplo n, NoTriplo pai, int valor) {
        if (n == null) { n = new NoTriplo(valor); n.pai = pai; return n; }
        // 👉 TROQUE AQUI: comparação da chave; se guardar Aluno, compare pelo atributo pedido (ex.: getMatricula()).
        if (valor < n.dado) n.esquerda = inserir(n.esquerda, n, valor);
        else if (valor > n.dado) n.direita = inserir(n.direita, n, valor);
        return n;
    }
    // 👉 TROQUE AQUI: true = sucessor (menor à direita); false = predecessor (maior à esquerda).
    // 👉 TROQUE AQUI: nome apagar e parâmetros devem coincidir com a assinatura pedida.
    public void apagar(int valor, boolean sucessor) {
        raiz = remover(raiz, valor, sucessor);
        if (raiz != null) raiz.pai = null;
    }
    private NoTriplo remover(NoTriplo n, int valor, boolean sucessor) {
        if (n == null) return null;
        // 👉 TROQUE AQUI: comparação da chave; se guardar Aluno, compare pelo atributo pedido (ex.: getMatricula()).
        if (valor < n.dado) n.esquerda = remover(n.esquerda, valor, sucessor);
        else if (valor > n.dado) n.direita = remover(n.direita, valor, sucessor);
        else {
            if (n.esquerda == null) {
                NoTriplo filho = n.direita;
                if (filho != null) filho.pai = n.pai;
                return filho;
            }
            if (n.direita == null) {
                NoTriplo filho = n.esquerda;
                if (filho != null) filho.pai = n.pai;
                return filho;
            }
            NoTriplo substituto = sucessor ? n.direita : n.esquerda;
            if (sucessor) while (substituto.esquerda != null) substituto = substituto.esquerda;
            else while (substituto.direita != null) substituto = substituto.direita;
            n.dado = substituto.dado;
            if (sucessor) n.direita = remover(n.direita, substituto.dado, true);
            else n.esquerda = remover(n.esquerda, substituto.dado, false);
        }
        if (n.esquerda != null) n.esquerda.pai = n;
        if (n.direita != null) n.direita.pai = n;
        return n;
    }
    // 👉 TROQUE AQUI: nome percurso e parâmetros devem coincidir com a assinatura pedida.
    public List<Integer> percurso(String ordem) { return percurso(raiz, ordem); }
    // 👉 TROQUE AQUI: nome percurso e parâmetros devem coincidir com a assinatura pedida.
    public static List<Integer> percurso(NoTriplo raiz, String ordem) {
        if (!ordem.equals("PRE") && !ordem.equals("EM") && !ordem.equals("POS"))
            throw new IllegalArgumentException("Use PRE, EM ou POS");
        List<Integer> saida = new ArrayList<>(); visitar(raiz, ordem, saida); return saida;
    }
    private static void visitar(NoTriplo n, String ordem, List<Integer> saida) {
        if (n == null) return;
        if (ordem.equals("PRE")) saida.add(n.dado);
        visitar(n.esquerda, ordem, saida);
        if (ordem.equals("EM")) saida.add(n.dado);
        visitar(n.direita, ordem, saida);
        if (ordem.equals("POS")) saida.add(n.dado);
    }
    // 👉 TROQUE AQUI: nome alvos e parâmetros devem coincidir com a assinatura pedida.
    public static List<Integer> alvos(List<Integer> percurso, int... posicoes) {
        // ⚠️ NÃO ESQUEÇA: a prova numera a partir de 1, List usa índices a partir de 0.
        List<Integer> resposta = new ArrayList<>();
        for (int p : posicoes) {
            if (p < 1 || p > percurso.size()) throw new IllegalArgumentException("Posição inválida");
            resposta.add(percurso.get(p - 1));
        }
        return resposta; // capture TODOS os valores ANTES de começar a remover!
    }
    public String desenhar() { return desenhar(raiz); }
    public static String desenhar(NoTriplo n) {
        StringBuilder s = new StringBuilder(); desenhar(n, "", "raiz", s); return s.toString();
    }
    private static void desenhar(NoTriplo n, String prefixo, String lado, StringBuilder s) {
        if (n == null) return;
        s.append(prefixo).append(lado).append(": ").append(n.dado).append('\n');
        desenhar(n.esquerda, prefixo + "  ", "E", s);
        desenhar(n.direita, prefixo + "  ", "D", s);
    }
}

/** Nó de árvore binária: dado, esquerda, direita e referência opcional ao pai.
 * Adapte os nomes dos getters aos fornecidos pelo professor. */
// 👉 TROQUE AQUI: NoTriplo é o nome da classe; use o da questão e ajuste também seus construtores.
class NoTriplo {
    // 👉 TROQUE AQUI: dado guarda a chave inteira; para objetos, adapte tipo, construtor e comparação por atributo.
    int dado;
    NoTriplo esquerda, direita, pai;
    int altura = 0;
    public NoTriplo(int dado) { this.dado = dado; }
    public int getDado() { return dado; }
    public NoTriplo getEsquerda() { return esquerda; }
    public NoTriplo getDireita() { return direita; }
    public NoTriplo getPai() { return pai; }
    public void setEsquerda(NoTriplo no) { esquerda = no; }
    public void setDireita(NoTriplo no) { direita = no; }
    public void setPai(NoTriplo no) { pai = no; }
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

ABB: menores à esquerda, maiores à direita; repetidos ignorados no exemplo. Pré = raiz/esquerda/direita; em = esquerda/raiz/direita; pós = esquerda/direita/raiz. Posições do enunciado começam em 1. Capture todas as chaves no percurso original antes de remover a primeira.
