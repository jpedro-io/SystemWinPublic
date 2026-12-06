# ESCOLHER O GRUPO DE DADOS POR MATRÍCULA

A questão pode definir uma fórmula diferente para cada operação. Calcule cada grupo independentemente; não use o mesmo grupo nas quatro questões por conveniência.

| Operação | Grupo de 0 a 19 |
|---|---|
| Pós-ordem da ABB | (soma de todos os dígitos × 5 + deslocamento) % 20 |
| Remoção indicada por posições | (produto dos dígitos > 2 × 7 + deslocamento) % 20 |
| Raiz da AVL | (soma dos últimos 3 dígitos × 11 + deslocamento) % 20 |
| k-ésimo da AVL | (produto dos dígitos não zero × 2 + deslocamento) % 20 |

## Código

> ⚠️ **ANTES DE USAR ESTE CÓDIGO**
> **Não esqueça de retirar os comentários didáticos do modelo**, inclusive `// 👉 TROQUE AQUI` e os avisos. Se forem exigidos comentários na resposta, escreva os seus, explicando a lógica que você compreendeu.
> **Adapte o exemplo à sua solução, não copie apenas os nomes do modelo.** Exemplos deste trecho: `i` → `indiceAtual`. Ao renomear, ajuste declarações e usos de forma consistente; a intenção é deixar a solução clara e refletir sua compreensão, não apenas fazer alterações superficiais.
> **Textos e outros detalhes:** mensagens e rótulos de apresentação podem ser personalizados quando o formato de saída for livre. Neste trecho, a mensagem `"Matrícula com pelo menos 3 dígitos e deslocamento 0..19"` pode ser reescrita se o enunciado não fixar o texto da saída.
> **Preserve o contrato da questão:** não mude nomes de classes/métodos fornecidos, assinaturas exigidas, getters, retornos, chaves, posições, regras de comparação ou códigos como `"PRE"`, `"EM"` e `"POS"` sem adaptar corretamente toda a lógica. Os comentários de cada linha continuam mostrando as mudanças específicas permitidas pelo enunciado.

```java
/** Calcula grupos de dados sem overflow no produto; adapte as fórmulas ao enunciado. */
// 👉 TROQUE AQUI: SelecionarGrupo é o nome da classe; use o da questão e ajuste também seus construtores.
public class SelecionarGrupo {
    public static int[] grupos(String matricula,int deslocamento) {
        if(matricula==null || !matricula.matches("[0-9]{3,}") || deslocamento<0 || deslocamento>19)
            throw new IllegalArgumentException("Matrícula com pelo menos 3 dígitos e deslocamento 0..19");
        // 👉 TROQUE AQUI: regras/fatores e módulo 20 devem acompanhar as fórmulas do enunciado.
        int soma=0,produtoMaiores2=1,somaUltimos3=0,produtoNaoZero=1;
        for(int i=0;i<matricula.length();i++) {
            int d=matricula.charAt(i)-'0';
            soma=(soma+d)%20;
            if(d>2) produtoMaiores2=(produtoMaiores2*d)%20;
            if(d!=0) produtoNaoZero=(produtoNaoZero*d)%20;
            if(i>=matricula.length()-3) somaUltimos3+=d;
        }
        // 👉 TROQUE AQUI: 5, 7, 11 e 2 são os multiplicadores de cada questão; deslocamento vem do enunciado.
        return new int[]{(soma*5+deslocamento)%20,(produtoMaiores2*7+deslocamento)%20,
            (somaUltimos3*11+deslocamento)%20,(produtoNaoZero*2+deslocamento)%20};
    }
    
}
```

## Exemplo

Matrícula **fictícia** `123456`, deslocamento 0: resultados `[5, 0, 5, 0]`. Depois, escolha na tabela fornecida pelo professor o grupo de dados correspondente a cada questão.

## Se a questão mudar

- 👉 Troque as constantes 5, 7, 11, 2 e 20 pelas da fórmula nova, inclusive o módulo aplicado durante os produtos.
- 👉 Troque o nome da classe/método, se o professor pedir outra assinatura.
- Não confunda a soma dos três últimos dígitos com o número formado por eles.
- O produto é reduzido módulo 20 durante o cálculo para evitar overflow.
- Produto sem fatores foi definido como 1; confirme o tratamento se esse caso existir no enunciado.
- Custo: O(d) para d dígitos; memória O(1).
