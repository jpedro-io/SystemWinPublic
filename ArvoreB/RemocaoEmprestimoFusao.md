# B — apagar, emprestar e fundir


## O que a questão pede / ideia

Se não existe a chave, não mexa. Remova da folha, ou troque por predecessor e remova sua ocorrência na folha. Se o nó ficar abaixo do mínimo, tente empréstimo esquerdo e depois direito; sem doador, funda. A separadora do pai desce na fusão. Corrija para cima.

## Código

> ⚠️ **ANTES DE USAR ESTE CÓDIGO**
> **Não esqueça de retirar os comentários didáticos do modelo**, inclusive `// 👉 TROQUE AQUI` e os avisos. Se forem exigidos comentários na resposta, escreva os seus, explicando a lógica que você compreendeu.
> **Adapte o exemplo à sua solução, não copie apenas os nomes do modelo.** Exemplos deste trecho: `n` → `noAtual`; `predecessor` → `chaveAnterior`; `i` → `indiceAtual`. Ao renomear, ajuste declarações e usos de forma consistente; a intenção é deixar a solução clara e refletir sua compreensão, não apenas fazer alterações superficiais.
> **Textos e outros detalhes:** mensagens e rótulos de apresentação podem ser personalizados quando o formato de saída for livre. Se acrescentar mensagens próprias, escreva o texto com suas palavras, desde que a questão não exija uma saída literal.
> **Preserve o contrato da questão:** não mude nomes de classes/métodos fornecidos, assinaturas exigidas, getters, retornos, chaves, posições, regras de comparação ou códigos como `"PRE"`, `"EM"` e `"POS"` sem adaptar corretamente toda a lógica. Os comentários de cada linha continuam mostrando as mudanças específicas permitidas pelo enunciado.

```java
// 👉 TROQUE AQUI: nome apagar e parâmetros devem coincidir com a assinatura pedida.
public void apagar(int x) {
        if(!contem(x)) return; // ausente = nenhuma mudança, nem redistribuição
        remover(raiz,x);
        if(raiz.chaves.isEmpty() && !raiz.folha()) raiz=raiz.filhos.get(0);
    }
private void remover(No n,int x) {
        int i=pos(n,x);
        if(i<n.chaves.size() && n.chaves.get(i)==x) {
            if(n.folha()) { n.chaves.remove(i); return; }
            // 👉 TROQUE AQUI: adotado predecessor (maior à esquerda).
            No p=n.filhos.get(i);
            while(!p.folha()) p=p.filhos.get(p.filhos.size()-1);
            int predecessor=p.chaves.get(p.chaves.size()-1);
            n.chaves.set(i,predecessor);
            remover(n.filhos.get(i),predecessor);
            reparar(n,i);
        } else if(!n.folha()) {
            remover(n.filhos.get(i),x); reparar(n,i);
        }
    }
private void reparar(No pai,int i) {
        No n=pai.filhos.get(i);
        if(n.chaves.size()>=minimo) return;
        if(i>0 && pai.filhos.get(i-1).chaves.size()>minimo) {
            No e=pai.filhos.get(i-1);
            n.chaves.add(0,pai.chaves.get(i-1));
            pai.chaves.set(i-1,e.chaves.remove(e.chaves.size()-1));
            if(!e.folha()) n.filhos.add(0,e.filhos.remove(e.filhos.size()-1));
        } else if(i+1<pai.filhos.size() && pai.filhos.get(i+1).chaves.size()>minimo) {
            No d=pai.filhos.get(i+1);
            n.chaves.add(pai.chaves.get(i)); pai.chaves.set(i,d.chaves.remove(0));
            if(!d.folha()) n.filhos.add(d.filhos.remove(0));
        } else {
            int k=i>0?i-1:i; // prefere fundir com irmão esquerdo
            No e=pai.filhos.get(k), d=pai.filhos.get(k+1);
            e.chaves.add(pai.chaves.remove(k)); e.chaves.addAll(d.chaves);
            e.filhos.addAll(d.filhos); pai.filhos.remove(k+1);
        }
    }
```

## Exemplo / passo a passo

Se a árvore foi montada com `[70,30,52,47,22,60]`, `apagar(15)` procura uma chave ausente: a árvore deve permanecer igual. Não provoque empréstimo ou fusão só porque uma exclusão foi solicitada. Primeiro confirme que a chave existe; depois corrija a ocupação, se necessário.

## Cuidados

- Corrigir depois de remover evita fusões grandes demais nas ordens ímpares.
- Não emprestar de um irmão que já esteja no mínimo.
- Empréstimo passa pela chave do pai.
- Se raiz ficar sem chaves e tiver filho, esse filho sobe.
- Se a questão não fixar prioridade dos irmãos nem substituto interno, declare sua escolha: aqui foi adotado predecessor/esquerda primeiro.

## Se a questão mudar

Outras prioridades podem gerar outro desenho válido; use o padrão de sala, não trate um desenho como resposta única.

## Custo

O(m log_m n) por exclusão; O(log n) quando m é fixo.

## Base completa do exemplo (opcional)

O trecho principal acima mostra a lógica da operação. Se quiser testar sem nenhum arquivo de apoio, a implementação abaixo reúne a estrutura, os nós e os métodos auxiliares. Não é necessário copiar uma estrutura inteira se ela já foi fornecida pelo professor.

<details>
<summary>Abrir implementação completa e adaptável</summary>

> ⚠️ **ANTES DE USAR ESTE CÓDIGO**
> **Não esqueça de retirar os comentários didáticos do modelo**, inclusive `// 👉 TROQUE AQUI` e os avisos. Se forem exigidos comentários na resposta, escreva os seus, explicando a lógica que você compreendeu.
> **Adapte o exemplo à sua solução, não copie apenas os nomes do modelo.** Exemplos deste trecho: `nova` → `novaRaiz`; `n` → `noAtual`; `esq` → `noEsquerdo`. Ao renomear, ajuste declarações e usos de forma consistente; a intenção é deixar a solução clara e refletir sua compreensão, não apenas fazer alterações superficiais.
> **Textos e outros detalhes:** mensagens e rótulos de apresentação podem ser personalizados quando o formato de saída for livre. Neste trecho, a mensagem `"Ordem >= 3"` pode ser reescrita se o enunciado não fixar o texto da saída.
> **Preserve o contrato da questão:** não mude nomes de classes/métodos fornecidos, assinaturas exigidas, getters, retornos, chaves, posições, regras de comparação ou códigos como `"PRE"`, `"EM"` e `"POS"` sem adaptar corretamente toda a lógica. Os comentários de cada linha continuam mostrando as mudanças específicas permitidas pelo enunciado.

```java
import java.util.*;
/** Árvore B de ordem m = máximo de filhos. Split após overflow.
 * Remoção bottom-up: funciona também nas ordens ímpares 3 e 5 das provas. */
// 👉 TROQUE AQUI: ArvoreB é o nome da classe; use o da questão e ajuste também seus construtores.
public class ArvoreB {
    // 👉 TROQUE AQUI: No é o nome da classe; use o da questão e ajuste também seus construtores.
    static class No {
        List<Integer> chaves = new ArrayList<>();
        List<No> filhos = new ArrayList<>();
        boolean folha() { return filhos.isEmpty(); }
    }
    final int ordem, minimo;
    No raiz = new No();
    public ArvoreB(int ordem) {
        if (ordem < 3) throw new IllegalArgumentException("Ordem >= 3");
        this.ordem = ordem; minimo = (ordem + 1) / 2 - 1;
    }
    private int pos(No n, int x) { int i=0; while(i<n.chaves.size() && x>n.chaves.get(i)) i++; return i; }
    // 👉 TROQUE AQUI: nome contem e parâmetros devem coincidir com a assinatura pedida.
    public boolean contem(int x) {
        No n=raiz;
        while(true) { int i=pos(n,x);
            if(i<n.chaves.size() && n.chaves.get(i)==x) return true;
            if(n.folha()) return false;
            n=n.filhos.get(i);
        }
    }
    // 👉 TROQUE AQUI: nome inserir e parâmetros devem coincidir com a assinatura pedida.
    public void inserir(int x) {
        if (contem(x)) return;
        inserir(raiz,x);
        if(raiz.chaves.size() >= ordem) {
            No nova=new No(); nova.filhos.add(raiz); dividir(nova,0); raiz=nova;
        }
    }
    private void inserir(No n,int x) {
        int i=pos(n,x);
        if(n.folha()) n.chaves.add(i,x);
        else {
            inserir(n.filhos.get(i),x);
            if(n.filhos.get(i).chaves.size()>=ordem) dividir(n,i);
        }
    }
    private void dividir(No pai,int i) {
        No esq=pai.filhos.get(i), dir=new No();
        int meio=esq.chaves.size()/2, promovida=esq.chaves.get(meio);
        dir.chaves.addAll(new ArrayList<>(esq.chaves.subList(meio+1,esq.chaves.size())));
        esq.chaves.subList(meio,esq.chaves.size()).clear();
        if(!esq.folha()) {
            dir.filhos.addAll(new ArrayList<>(esq.filhos.subList(meio+1,esq.filhos.size())));
            esq.filhos.subList(meio+1,esq.filhos.size()).clear();
        }
        pai.chaves.add(i,promovida); pai.filhos.add(i+1,dir);
    }
    // 👉 TROQUE AQUI: nome apagar e parâmetros devem coincidir com a assinatura pedida.
    public void apagar(int x) {
        if(!contem(x)) return; // ausente = nenhuma mudança, nem redistribuição
        remover(raiz,x);
        if(raiz.chaves.isEmpty() && !raiz.folha()) raiz=raiz.filhos.get(0);
    }
    private void remover(No n,int x) {
        int i=pos(n,x);
        if(i<n.chaves.size() && n.chaves.get(i)==x) {
            if(n.folha()) { n.chaves.remove(i); return; }
            // 👉 TROQUE AQUI: adotado predecessor (maior à esquerda).
            No p=n.filhos.get(i);
            while(!p.folha()) p=p.filhos.get(p.filhos.size()-1);
            int predecessor=p.chaves.get(p.chaves.size()-1);
            n.chaves.set(i,predecessor);
            remover(n.filhos.get(i),predecessor);
            reparar(n,i);
        } else if(!n.folha()) {
            remover(n.filhos.get(i),x); reparar(n,i);
        }
    }
    private void reparar(No pai,int i) {
        No n=pai.filhos.get(i);
        if(n.chaves.size()>=minimo) return;
        if(i>0 && pai.filhos.get(i-1).chaves.size()>minimo) {
            No e=pai.filhos.get(i-1);
            n.chaves.add(0,pai.chaves.get(i-1));
            pai.chaves.set(i-1,e.chaves.remove(e.chaves.size()-1));
            if(!e.folha()) n.filhos.add(0,e.filhos.remove(e.filhos.size()-1));
        } else if(i+1<pai.filhos.size() && pai.filhos.get(i+1).chaves.size()>minimo) {
            No d=pai.filhos.get(i+1);
            n.chaves.add(pai.chaves.get(i)); pai.chaves.set(i,d.chaves.remove(0));
            if(!d.folha()) n.filhos.add(d.filhos.remove(0));
        } else {
            int k=i>0?i-1:i; // prefere fundir com irmão esquerdo
            No e=pai.filhos.get(k), d=pai.filhos.get(k+1);
            e.chaves.add(pai.chaves.remove(k)); e.chaves.addAll(d.chaves);
            e.filhos.addAll(d.filhos); pai.filhos.remove(k+1);
        }
    }
    // 👉 TROQUE AQUI: nome emOrdem e parâmetros devem coincidir com a assinatura pedida.
    public List<Integer> emOrdem() { List<Integer> r=new ArrayList<>(); em(raiz,r); return r; }
    private void em(No n,List<Integer> r) {
        for(int i=0;i<n.chaves.size();i++) { if(!n.folha()) em(n.filhos.get(i),r); r.add(n.chaves.get(i)); }
        if(!n.folha()) em(n.filhos.get(n.chaves.size()),r);
    }
    public String desenhar() { StringBuilder s=new StringBuilder(); desenhar(raiz,"","raiz",s); return s.toString(); }
    private void desenhar(No n,String prefixo,String nome,StringBuilder s) {
        s.append(prefixo).append(nome).append(": ").append(n.chaves).append('\n');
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

B: ordem m = máximo de filhos; máximo m−1 chaves; mínimo de não raiz = ceil(m/2)−1 chaves. Divisão após overflow, promovendo e retirando a mediana do filho. Exclusão por predecessor; empréstimo esquerdo primeiro, depois direito; sem doador, fusão com esquerdo quando possível. Ausente não altera a árvore. Essas preferências podem mudar o desenho final se a questão não as fixar.
