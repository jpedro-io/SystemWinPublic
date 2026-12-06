# ROTAÇÃO SIMPLES À DIREITA


## O que a questão pede / ideia

Salve o filho que subirá e a subárvore intermediária T2 antes de mexer nas referências. T2 muda de pai, mas seus nós não desaparecem. Retorne a nova raiz. O desenho também mostra T0: se a classe tiver pai, reconecte o antigo pai.

## Código

> ⚠️ **ANTES DE USAR ESTE CÓDIGO**
> **Não esqueça de retirar os comentários didáticos do modelo**, inclusive `// 👉 TROQUE AQUI` e os avisos. Se forem exigidos comentários na resposta, escreva os seus, explicando a lógica que você compreendeu.
> **Adapte o exemplo à sua solução, não copie apenas os nomes do modelo.** Exemplos deste trecho: `t2` → `subarvoreCentral`; `nova` → `novaRaiz`; `n` → `noAtual`. Ao renomear, ajuste declarações e usos de forma consistente; a intenção é deixar a solução clara e refletir sua compreensão, não apenas fazer alterações superficiais.
> **Textos e outros detalhes:** mensagens e rótulos de apresentação podem ser personalizados quando o formato de saída for livre. Se acrescentar mensagens próprias, escreva o texto com suas palavras, desde que a questão não exija uma saída literal.
> **Preserve o contrato da questão:** não mude nomes de classes/métodos fornecidos, assinaturas exigidas, getters, retornos, chaves, posições, regras de comparação ou códigos como `"PRE"`, `"EM"` e `"POS"` sem adaptar corretamente toda a lógica. Os comentários de cada linha continuam mostrando as mudanças específicas permitidas pelo enunciado.

```java
// 👉 TROQUE AQUI: ArvoreAVL é o nome da classe; use o da questão e ajuste também seus construtores.
public class ArvoreAVL {

    // Classe de apoio; adapte os nomes dos acessores ao NoTriplo do professor.
    // 👉 TROQUE AQUI: NoTriplo é o nome da classe; use o da questão e ajuste também seus construtores.
    public static class NoTriplo {
        // 👉 TROQUE AQUI: dado guarda a chave inteira; para objetos, adapte tipo, construtor e comparação por atributo.
        int dado; NoTriplo esquerda, direita, pai;
        public NoTriplo(int dado) { this.dado=dado; }
        public int getDado() { return dado; }
        public NoTriplo getEsquerda() { return esquerda; }
        public NoTriplo getDireita() { return direita; }
        public NoTriplo getPai() { return pai; }
        public void setEsquerda(NoTriplo n) { esquerda=n; }
        public void setDireita(NoTriplo n) { direita=n; }
        public void setPai(NoTriplo n) { pai=n; }
    }

    // 👉 TROQUE AQUI: nome rotacaoDireita e parâmetros devem coincidir com a assinatura pedida.
    public static NoTriplo rotacaoDireita(NoTriplo b) {
        // 👉 TROQUE AQUI: NoTriplo/getEsquerda são os nomes do modelo; adapte aos acessores do professor.
        if(b==null || b.getEsquerda()==null) return b;
        // 👉 TROQUE AQUI: NoTriplo/getEsquerda são os nomes do modelo; adapte aos acessores do professor.
        NoTriplo nova=b.getEsquerda();
        NoTriplo t2=nova.getDireita();
        NoTriplo antigoPai=b.getPai();
        b.setEsquerda(t2);
        if(t2!=null) t2.setPai(b);
        nova.setDireita(b);
        b.setPai(nova);
        nova.setPai(antigoPai);
        if(antigoPai!=null) {
            if(antigoPai.getEsquerda()==b) antigoPai.setEsquerda(nova);
            else if(antigoPai.getDireita()==b) antigoPai.setDireita(nova);
        }
        return nova; // se b era a raiz global, guardar o retorno no atributo raiz
    }

    
}
```

## Exemplo / passo a passo

Antes: b com filho E=a; a tem filhos T1 e T2; b tem D=T3. Depois: a com E=T1 e D=b; b tem E=T2 e D=T3.

### Versão sem campos de pai/altura

Se `NoTriplo` guardar somente os filhos, a ligação com T0 fica a cargo de quem chama. Não copie esta versão se também precisar manter referências de pai.

> ⚠️ **ANTES DE USAR ESTE CÓDIGO**
> **Não esqueça de retirar os comentários didáticos do modelo**, inclusive `// 👉 TROQUE AQUI` e os avisos. Se forem exigidos comentários na resposta, escreva os seus, explicando a lógica que você compreendeu.
> **Adapte o exemplo à sua solução, não copie apenas os nomes do modelo.** Exemplos deste trecho: `t2` → `subarvoreCentral`; `a` → `noA`; `b` → `noB`. Ao renomear, ajuste declarações e usos de forma consistente; a intenção é deixar a solução clara e refletir sua compreensão, não apenas fazer alterações superficiais.
> **Textos e outros detalhes:** mensagens e rótulos de apresentação podem ser personalizados quando o formato de saída for livre. Se acrescentar mensagens próprias, escreva o texto com suas palavras, desde que a questão não exija uma saída literal.
> **Preserve o contrato da questão:** não mude nomes de classes/métodos fornecidos, assinaturas exigidas, getters, retornos, chaves, posições, regras de comparação ou códigos como `"PRE"`, `"EM"` e `"POS"` sem adaptar corretamente toda a lógica. Os comentários de cada linha continuam mostrando as mudanças específicas permitidas pelo enunciado.

```java
// 👉 TROQUE AQUI: nome rotacaoDireita e parâmetros devem coincidir com a assinatura pedida.
public static NoTriplo rotacaoDireita(NoTriplo b) {
    // 👉 TROQUE AQUI: NoTriplo/getEsquerda são os nomes do modelo; adapte aos acessores do professor.
    if (b == null || b.getEsquerda() == null) return b;
    // 👉 TROQUE AQUI: NoTriplo/getEsquerda são os nomes do modelo; adapte aos acessores do professor.
    NoTriplo a = b.getEsquerda();
    NoTriplo t2 = a.getDireita();
    b.setEsquerda(t2);
    a.setDireita(b);
    return a; // chamada: raizDaSubarvore = rotacaoDireita(raizDaSubarvore)
}
```


## Cuidados

- T0 pode ser null: a subárvore era a árvore inteira; nesse caso guarde o retorno no atributo raiz.
- T2 pode ser null: não acessar seu pai sem testar.
- Se usar alturas armazenadas, atualize-as no nó que desceu e depois na nova raiz.
- Quando o enunciado pedir apenas a rotação, a implementação pode manter somente estrutura e pais, sem acrescentar um cache de altura.

## Se a questão mudar

Getters diferentes: adapte `getEsquerda/getDireita` e os setters. Rotação dupla: componha duas simples na ordem da ficha `RotacoesDuplas.md` nesta pasta.

## Custo

O(1) tempo e memória; atualização de altura por cache também O(1).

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
