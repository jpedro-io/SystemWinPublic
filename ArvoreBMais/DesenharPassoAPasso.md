# B+ — como entregar o desenho pedido


## O que a questão pede / ideia

Anote o estado depois de cada operação; marque quais nós são índices e quais são folhas. Em cada nível, desenhe filhos em ordem. Una folhas por setas. Para avaliar o resultado, confira dados, limites, separadores e profundidade das folhas.

## Código

> ⚠️ **ANTES DE USAR ESTE CÓDIGO**
> **Não esqueça de retirar os comentários didáticos do modelo**, inclusive `// 👉 TROQUE AQUI` e os avisos. Se forem exigidos comentários na resposta, escreva os seus, explicando a lógica que você compreendeu.
> **Adapte o exemplo à sua solução, não copie apenas os nomes do modelo.** Exemplos deste trecho: `x` → `chaveAtual`. Ao renomear, ajuste declarações e usos de forma consistente; a intenção é deixar a solução clara e refletir sua compreensão, não apenas fazer alterações superficiais.
> **Textos e outros detalhes:** mensagens e rótulos de apresentação podem ser personalizados quando o formato de saída for livre. Neste trecho, a mensagem `"Após inserir "` pode ser reescrita se o enunciado não fixar o texto da saída.
> **Preserve o contrato da questão:** não mude nomes de classes/métodos fornecidos, assinaturas exigidas, getters, retornos, chaves, posições, regras de comparação ou códigos como `"PRE"`, `"EM"` e `"POS"` sem adaptar corretamente toda a lógica. Os comentários de cada linha continuam mostrando as mudanças específicas permitidas pelo enunciado.

```java
// 👉 TROQUE AQUI: classe instanciada e dados de exemplo; preserve a ordem de inserção da questão.
ArvoreBMais arvore = new ArvoreBMais(3);
// 👉 TROQUE AQUI: sequência de entrada, exatamente na ordem dada no enunciado.
int[] dados = {55,37,71,86,90,10,17,22,30,35}; // TROQUE AQUI
for (int x : dados) {
    arvore.inserir(x);
    System.out.println("Após inserir " + x);
    System.out.println(arvore.desenhar());
}
```

## Exemplo / passo a passo

Execute o laço do exemplo para obter um desenho após cada inserção. Para exclusões, intercale `arvore.apagar(chave)` na sequência solicitada e desenhe novamente.

## Cuidados

- Índices não entram duas vezes na lista de dados.
- Todas as folhas no mesmo nível.
- Nenhum interno com um só filho, salvo transitoriamente antes de reduzir a raiz.
- `F0,F1,F2` são rótulos de filho, não dados.

## Se a questão mudar

Na árvore B, não marque internos como meras cópias: as chaves de índice também são dados da árvore B.

## Custo

Desenhar todos os estados pode gerar O(n²) caracteres; isso não é o custo de uma única inserção.

## Base completa do exemplo (opcional)

O trecho principal acima mostra a lógica da operação. Se quiser testar sem nenhum arquivo de apoio, a implementação abaixo reúne a estrutura, os nós e os métodos auxiliares. Não é necessário copiar uma estrutura inteira se ela já foi fornecida pelo professor.

<details>
<summary>Abrir implementação completa e adaptável</summary>

> ⚠️ **ANTES DE USAR ESTE CÓDIGO**
> **Não esqueça de retirar os comentários didáticos do modelo**, inclusive `// 👉 TROQUE AQUI` e os avisos. Se forem exigidos comentários na resposta, escreva os seus, explicando a lógica que você compreendeu.
> **Adapte o exemplo à sua solução, não copie apenas os nomes do modelo.** Exemplos deste trecho: `dados` → `valoresEntrada`; `nova` → `novaRaiz`; `n` → `noAtual`. Ao renomear, ajuste declarações e usos de forma consistente; a intenção é deixar a solução clara e refletir sua compreensão, não apenas fazer alterações superficiais.
> **Textos e outros detalhes:** mensagens e rótulos de apresentação podem ser personalizados quando o formato de saída for livre. Neste trecho, a mensagem `"Ordem >= 3"` pode ser reescrita se o enunciado não fixar o texto da saída.
> **Preserve o contrato da questão:** não mude nomes de classes/métodos fornecidos, assinaturas exigidas, getters, retornos, chaves, posições, regras de comparação ou códigos como `"PRE"`, `"EM"` e `"POS"` sem adaptar corretamente toda a lógica. Os comentários de cada linha continuam mostrando as mudanças específicas permitidas pelo enunciado.

```java
import java.util.*;
/** B+ ordem m: internos têm até m filhos; folhas até m-1 dados.
 * Separador = menor dado do filho à direita. Folha divide com ceil(m/2) à esquerda.
 * Internos dividem lista de filhos. Remoção e correção bottom-up. */
// 👉 TROQUE AQUI: ArvoreBMais é o nome da classe; use o da questão e ajuste também seus construtores.
public class ArvoreBMais {
    // 👉 TROQUE AQUI: No é o nome da classe; use o da questão e ajuste também seus construtores.
    static class No {
        boolean folha;
        List<Integer> chaves=new ArrayList<>();
        List<No> filhos=new ArrayList<>();
        No proxima;
        int menorDado; // cache para reconstruir separadores em O(m), sem descer até folhas
        No(boolean folha) { this.folha=folha; }
    }
    final int ordem, minFolha, minFilhos;
    No raiz=new No(true);
    public ArvoreBMais(int ordem) {
        if(ordem<3) throw new IllegalArgumentException("Ordem >= 3");
        this.ordem=ordem; minFolha=ordem/2; minFilhos=(ordem+1)/2;
    }
    private int filho(No n,int x) { int i=0; while(i<n.chaves.size() && x>=n.chaves.get(i)) i++; return i; }
    private int menor(No n) { return n.menorDado; }
    private void atualizar(No n) {
        if(n.folha) { n.menorDado=n.chaves.isEmpty()?0:n.chaves.get(0); return; }
        n.menorDado=menor(n.filhos.get(0));
        n.chaves.clear(); for(int i=1;i<n.filhos.size();i++) n.chaves.add(menor(n.filhos.get(i)));
    }
    // 👉 TROQUE AQUI: nome contem e parâmetros devem coincidir com a assinatura pedida.
    public boolean contem(int x) {
        No n=raiz; while(!n.folha) n=n.filhos.get(filho(n,x)); return n.chaves.contains(x);
    }
    // 👉 TROQUE AQUI: nome inserir e parâmetros devem coincidir com a assinatura pedida.
    public void inserir(int x) {
        if(contem(x)) return;
        No direita=inserir(raiz,x);
        if(direita!=null) { No nova=new No(false); nova.filhos.add(raiz); nova.filhos.add(direita); atualizar(nova); raiz=nova; }
    }
    private No inserir(No n,int x) {
        if(n.folha) {
            int i=Collections.binarySearch(n.chaves,x); n.chaves.add(-i-1,x); atualizar(n);
            if(n.chaves.size()<ordem) return null;
            int corte=(n.chaves.size()+1)/2;
            No d=new No(true);
            d.chaves.addAll(new ArrayList<>(n.chaves.subList(corte,n.chaves.size())));
            n.chaves.subList(corte,n.chaves.size()).clear();
            d.proxima=n.proxima; n.proxima=d; atualizar(n); atualizar(d); return d; // COPIA o separador no pai
        }
        int i=filho(n,x); No d=inserir(n.filhos.get(i),x);
        if(d!=null) n.filhos.add(i+1,d);
        atualizar(n);
        if(n.filhos.size()<=ordem) return null;
        int corte=(n.filhos.size()+1)/2;
        No novo=new No(false);
        novo.filhos.addAll(new ArrayList<>(n.filhos.subList(corte,n.filhos.size())));
        n.filhos.subList(corte,n.filhos.size()).clear();
        atualizar(n); atualizar(novo); return novo;
    }
    // 👉 TROQUE AQUI: nome apagar e parâmetros devem coincidir com a assinatura pedida.
    public void apagar(int x) {
        if(!contem(x)) return;
        remover(raiz,x);
        if(!raiz.folha && raiz.filhos.size()==1) raiz=raiz.filhos.get(0);
    }
    private int tamanho(No n) { return n.folha?n.chaves.size():n.filhos.size(); }
    private int minimo(No n) { return n.folha?minFolha:minFilhos; }
    private void remover(No n,int x) {
        if(n.folha) { n.chaves.remove(Integer.valueOf(x)); atualizar(n); return; }
        int i=filho(n,x); remover(n.filhos.get(i),x);
        reparar(n,i); atualizar(n); // separadores podem mudar SEM underflow
    }
    private void reparar(No pai,int i) {
        No n=pai.filhos.get(i);
        if(tamanho(n)>=minimo(n)) return;
        if(i>0 && tamanho(pai.filhos.get(i-1))>minimo(n)) {
            No e=pai.filhos.get(i-1);
            if(n.folha) { n.chaves.add(0,e.chaves.remove(e.chaves.size()-1)); atualizar(e); atualizar(n); }
            else { n.filhos.add(0,e.filhos.remove(e.filhos.size()-1)); atualizar(e); atualizar(n); }
        } else if(i+1<pai.filhos.size() && tamanho(pai.filhos.get(i+1))>minimo(n)) {
            No d=pai.filhos.get(i+1);
            if(n.folha) { n.chaves.add(d.chaves.remove(0)); atualizar(d); atualizar(n); }
            else { n.filhos.add(d.filhos.remove(0)); atualizar(d); atualizar(n); }
        } else {
            int k=i>0?i-1:i;
            No e=pai.filhos.get(k), d=pai.filhos.get(k+1);
            if(n.folha) { e.chaves.addAll(d.chaves); e.proxima=d.proxima; atualizar(e); }
            else { e.filhos.addAll(d.filhos); atualizar(e); }
            pai.filhos.remove(k+1);
        }
    }
    // 👉 TROQUE AQUI: nome dados e parâmetros devem coincidir com a assinatura pedida.
    public List<Integer> dados() {
        List<Integer> r=new ArrayList<>(); No n=raiz;
        while(!n.folha) n=n.filhos.get(0);
        while(n!=null) { r.addAll(n.chaves); n=n.proxima; } return r;
    }
    public String desenhar() { StringBuilder s=new StringBuilder(); desenhar(raiz,"","raiz",s); s.append("Folhas: "); No n=raiz;
        while(!n.folha) n=n.filhos.get(0);
        while(n!=null) { s.append(n.chaves); n=n.proxima; if(n!=null) s.append(" -> "); }
        s.append('\n'); return s.toString();
    }
    private void desenhar(No n,String prefixo,String nome,StringBuilder s) {
        s.append(prefixo).append(nome).append(n.folha?" folha: ":" índice: ").append(n.chaves).append('\n');
        for(int i=0;i<n.filhos.size();i++) desenhar(n.filhos.get(i),prefixo+"  ","F"+i,s);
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

B+: ordem m = máximo de filhos; folhas até m−1 dados e mínimo ceil((m−1)/2), exceto raiz. Separador é o menor dado do filho à direita; igualdade desce à direita. No overflow de folha, ficam ceil(m/2) dados à esquerda: ordem 3 divide 2/1 e ordem 5 divide 3/2; o mínimo da direita é COPIADO ao pai. Preferir empréstimo/fusão pelo irmão esquerdo quando possível; manter folhas encadeadas e atualizar separadores. Outra regra de divisão pode gerar um desenho diferente e válido. Siga a convenção de sala.
