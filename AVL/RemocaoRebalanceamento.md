# AVL — remover com predecessor e rebalancear


## O que a questão pede / ideia

Capture os dois alvos na pós-ordem original. Remova na ordem citada com o maior da esquerda quando houver dois filhos. Ao retornar da recursão, atualize altura e balanceie cada ancestral. **Remover de AVL não é somente remover de ABB**.

## Código

> ⚠️ **ANTES DE USAR ESTE CÓDIGO**
> **Não esqueça de retirar os comentários didáticos do modelo**, inclusive `// 👉 TROQUE AQUI` e os avisos. Se forem exigidos comentários na resposta, escreva os seus, explicando a lógica que você compreendeu.
> **Adapte o exemplo à sua solução, não copie apenas os nomes do modelo.** Exemplos deste trecho: `n` → `noAtual`; `valor` → `chaveInformada`; `filho` → `noFilho`. Ao renomear, ajuste declarações e usos de forma consistente; a intenção é deixar a solução clara e refletir sua compreensão, não apenas fazer alterações superficiais.
> **Textos e outros detalhes:** mensagens e rótulos de apresentação podem ser personalizados quando o formato de saída for livre. Se acrescentar mensagens próprias, escreva o texto com suas palavras, desde que a questão não exija uma saída literal.
> **Preserve o contrato da questão:** não mude nomes de classes/métodos fornecidos, assinaturas exigidas, getters, retornos, chaves, posições, regras de comparação ou códigos como `"PRE"`, `"EM"` e `"POS"` sem adaptar corretamente toda a lógica. Os comentários de cada linha continuam mostrando as mudanças específicas permitidas pelo enunciado.

```java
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
            if (n.esquerda == null || n.direita == null) {
                NoTriplo filho = n.esquerda != null ? n.esquerda : n.direita;
                if (filho != null) filho.pai = n.pai;
                return filho;
            }
            NoTriplo troca = sucessor ? n.direita : n.esquerda;
            if (sucessor) while (troca.esquerda != null) troca = troca.esquerda;
            else while (troca.direita != null) troca = troca.direita;
            n.dado = troca.dado;
            if (sucessor) n.direita = remover(n.direita, troca.dado, true);
            else n.esquerda = remover(n.esquerda, troca.dado, false);
        }
        if (n.esquerda != null) n.esquerda.pai = n;
        if (n.direita != null) n.direita.pai = n;
        return balancear(n); // rebalancear TODOS os ancestrais
    }
```

## Exemplo / passo a passo

Sequência de uso:
> ⚠️ **ANTES DE USAR ESTE CÓDIGO**
> **Não esqueça de retirar os comentários didáticos do modelo**, inclusive `// 👉 TROQUE AQUI` e os avisos. Se forem exigidos comentários na resposta, escreva os seus, explicando a lógica que você compreendeu.
> **Adapte o exemplo à sua solução, não copie apenas os nomes do modelo.** Exemplos deste trecho: `valor` → `chaveInformada`; `alvos` → `chavesSelecionadas`. Ao renomear, ajuste declarações e usos de forma consistente; a intenção é deixar a solução clara e refletir sua compreensão, não apenas fazer alterações superficiais.
> **Textos e outros detalhes:** mensagens e rótulos de apresentação podem ser personalizados quando o formato de saída for livre. Se acrescentar mensagens próprias, escreva o texto com suas palavras, desde que a questão não exija uma saída literal.
> **Preserve o contrato da questão:** não mude nomes de classes/métodos fornecidos, assinaturas exigidas, getters, retornos, chaves, posições, regras de comparação ou códigos como `"PRE"`, `"EM"` e `"POS"` sem adaptar corretamente toda a lógica. Os comentários de cada linha continuam mostrando as mudanças específicas permitidas pelo enunciado.

```java
// 👉 TROQUE AQUI: nomes dos objetos, método e condição indicados pelo enunciado; não altere a lógica de ponteiros.
List<Integer> origem = arvore.percurso("POS");
List<Integer> alvos = ArvoreABB.alvos(origem, 5, 10);
for (int valor : alvos) arvore.apagar(valor, false);
System.out.println(arvore.percurso("PRE"));
```

## Cuidados

- Não usar o percurso da árvore já modificada para escolher o segundo alvo.
- Na remoção o filho pesado pode ter FB=0: a rotação é simples.
- Pode haver mais de uma rotação ao subir.
- A base completa mantém pai e altura; os métodos de rotação também estão nas fichas correspondentes.

## Se a questão mudar

Troque `false` para `true` se a prova pedir menor da direita (sucessor).

## Custo

O(log n) por remoção; o percurso original custa O(n).

## Base completa do exemplo (opcional)

O trecho principal acima mostra a lógica da operação. Se quiser testar sem nenhum arquivo de apoio, a implementação abaixo reúne a estrutura, os nós e os métodos auxiliares. Não é necessário copiar uma estrutura inteira se ela já foi fornecida pelo professor.

<details>
<summary>Abrir implementação completa e adaptável</summary>

> ⚠️ **ANTES DE USAR ESTE CÓDIGO**
> **Não esqueça de retirar os comentários didáticos do modelo**, inclusive `// 👉 TROQUE AQUI` e os avisos. Se forem exigidos comentários na resposta, escreva os seus, explicando a lógica que você compreendeu.
> **Adapte o exemplo à sua solução, não copie apenas os nomes do modelo.** Exemplos deste trecho: `saida` → `valoresVisitados`; `paiAntigo` → `paiOriginal`; `t2` → `subarvoreCentral`. Ao renomear, ajuste declarações e usos de forma consistente; a intenção é deixar a solução clara e refletir sua compreensão, não apenas fazer alterações superficiais.
> **Textos e outros detalhes:** mensagens e rótulos de apresentação podem ser personalizados quando o formato de saída for livre. Se acrescentar mensagens próprias, escreva o texto com suas palavras, desde que a questão não exija uma saída literal.
> **Preserve o contrato da questão:** não mude nomes de classes/métodos fornecidos, assinaturas exigidas, getters, retornos, chaves, posições, regras de comparação ou códigos como `"PRE"`, `"EM"` e `"POS"` sem adaptar corretamente toda a lógica. Os comentários de cada linha continuam mostrando as mudanças específicas permitidas pelo enunciado.

```java
import java.util.*;
/** AVL: altura(null)=-1; altura(folha)=0; FB=altura(E)-altura(D). */
// 👉 TROQUE AQUI: ArvoreAVL é o nome da classe; use o da questão e ajuste também seus construtores.
public class ArvoreAVL {
    // 👉 TROQUE AQUI: raiz é o atributo da árvore; se o enunciado usar outro nome, adapte todas as referências.
    public NoTriplo raiz;
    // 👉 TROQUE AQUI: nome calcularAltura e parâmetros devem coincidir com a assinatura pedida.
    public static int calcularAltura(NoTriplo raiz) {
        if (raiz == null) return -1;
        return 1 + Math.max(calcularAltura(raiz.esquerda), calcularAltura(raiz.direita));
    }
    private static int h(NoTriplo n) { return n == null ? -1 : n.altura; }
    private static void atualizar(NoTriplo n) { n.altura = 1 + Math.max(h(n.esquerda), h(n.direita)); }
    private static int fb(NoTriplo n) { return n == null ? 0 : h(n.esquerda) - h(n.direita); }
    private static void religarPai(NoTriplo pai, NoTriplo antigo, NoTriplo novo) {
        if (pai != null) {
            if (pai.esquerda == antigo) pai.esquerda = novo;
            else if (pai.direita == antigo) pai.direita = novo;
        }
        novo.pai = pai;
    }
    // 👉 TROQUE AQUI: nome rotacaoDireita e parâmetros devem coincidir com a assinatura pedida.
    public static NoTriplo rotacaoDireita(NoTriplo b) {
        if (b == null || b.esquerda == null) return b;
        NoTriplo a = b.esquerda;
        NoTriplo t2 = a.direita;
        NoTriplo paiAntigo = b.pai; // T0: pode ser null
        b.esquerda = t2;
        if (t2 != null) t2.pai = b; // ⚠️ NÃO ESQUEÇA: T2 pode não existir
        a.direita = b;
        b.pai = a;
        religarPai(paiAntigo, b, a);
        atualizar(b); // primeiro o nó que desceu
        atualizar(a); // depois a nova raiz
        return a;     // quem chamou deve guardar a nova raiz
    }
    // 👉 TROQUE AQUI: nome rotacaoEsquerda e parâmetros devem coincidir com a assinatura pedida.
    public static NoTriplo rotacaoEsquerda(NoTriplo b) {
        if (b == null || b.direita == null) return b;
        NoTriplo c = b.direita;
        NoTriplo t2 = c.esquerda;
        NoTriplo paiAntigo = b.pai;
        b.direita = t2;
        if (t2 != null) t2.pai = b;
        c.esquerda = b;
        b.pai = c;
        religarPai(paiAntigo, b, c);
        atualizar(b);
        atualizar(c);
        return c;
    }
    private static NoTriplo balancear(NoTriplo n) {
        atualizar(n);
        if (fb(n) > 1) {
            if (fb(n.esquerda) < 0) n.esquerda = rotacaoEsquerda(n.esquerda); // ED
            return rotacaoDireita(n); // EE; na remoção, inclui filho com FB=0
        }
        if (fb(n) < -1) {
            if (fb(n.direita) > 0) n.direita = rotacaoDireita(n.direita); // DE
            return rotacaoEsquerda(n); // DD; na remoção, inclui filho com FB=0
        }
        return n;
    }
    // 👉 TROQUE AQUI: nome inserir e parâmetros devem coincidir com a assinatura pedida.
    public void inserir(int valor) { raiz = inserir(raiz, null, valor); raiz.pai = null; }
    private NoTriplo inserir(NoTriplo n, NoTriplo pai, int valor) {
        if (n == null) { n = new NoTriplo(valor); n.pai = pai; return n; }
        // 👉 TROQUE AQUI: comparação da chave; se guardar Aluno, compare pelo atributo pedido (ex.: getMatricula()).
        if (valor < n.dado) n.esquerda = inserir(n.esquerda, n, valor);
        else if (valor > n.dado) n.direita = inserir(n.direita, n, valor);
        else return n;
        return balancear(n);
    }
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
            if (n.esquerda == null || n.direita == null) {
                NoTriplo filho = n.esquerda != null ? n.esquerda : n.direita;
                if (filho != null) filho.pai = n.pai;
                return filho;
            }
            NoTriplo troca = sucessor ? n.direita : n.esquerda;
            if (sucessor) while (troca.esquerda != null) troca = troca.esquerda;
            else while (troca.direita != null) troca = troca.direita;
            n.dado = troca.dado;
            if (sucessor) n.direita = remover(n.direita, troca.dado, true);
            else n.esquerda = remover(n.esquerda, troca.dado, false);
        }
        if (n.esquerda != null) n.esquerda.pai = n;
        if (n.direita != null) n.direita.pai = n;
        return balancear(n); // rebalancear TODOS os ancestrais
    }
    // 👉 TROQUE AQUI: nome contarNaoFolhaImpares e parâmetros devem coincidir com a assinatura pedida.
    public int contarNaoFolhaImpares() { return contar(raiz, false); }
    // 👉 TROQUE AQUI: nome contarNaoFolhaPares e parâmetros devem coincidir com a assinatura pedida.
    public int contarNaoFolhaPares() { return contar(raiz, true); }
    private int contar(NoTriplo n, boolean pares) {
        if (n == null) return 0;
        // 👉 TROQUE AQUI: folha/não folha é o critério estrutural; "||" aceita nó com apenas um filho.
        boolean naoFolha = n.esquerda != null || n.direita != null; // OU, não E
        // 👉 TROQUE AQUI: regra da contagem (par: % 2 == 0; ímpar: % 2 != 0; outro atributo: use seu getter).
        boolean atende = pares ? n.dado % 2 == 0 : n.dado % 2 != 0;
        int atual = naoFolha && atende ? 1 : 0; // processa raiz: pré-ordem
        int esquerda = contar(n.esquerda, pares);
        int direita = contar(n.direita, pares);
        return atual + esquerda + direita;
    }
    // 👉 TROQUE AQUI: nome percurso e parâmetros devem coincidir com a assinatura pedida.
    public List<Integer> percurso(String ordem) { List<Integer> saida = new ArrayList<>(); visitar(raiz, ordem, saida); return saida; }
    public String desenhar() { StringBuilder s = new StringBuilder(); desenharNo(raiz, "", "raiz", s); return s.toString(); }

    private static void visitar(NoTriplo n, String ordem, List<Integer> saida) {
            if (n == null) return;
            if (ordem.equals("PRE")) saida.add(n.dado);
            visitar(n.esquerda, ordem, saida);
            if (ordem.equals("EM")) saida.add(n.dado);
            visitar(n.direita, ordem, saida);
            if (ordem.equals("POS")) saida.add(n.dado);
        }
    private static void desenharNo(NoTriplo n, String prefixo, String lado, StringBuilder s) {
            if (n == null) return;
            s.append(prefixo).append(lado).append(": ").append(n.dado).append('\n');
            desenharNo(n.esquerda, prefixo + "  ", "E", s);
            desenharNo(n.direita, prefixo + "  ", "D", s);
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

AVL: altura(null) = −1 e altura(folha) = 0; FB = altura(esquerda) − altura(direita). Se o nó tiver pai, mantenha as referências após a rotação. Se não tiver, quem chama deve religar a raiz retornada. Na remoção, rebalanceie até a raiz.
