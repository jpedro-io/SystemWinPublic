# Estruturas de Dados — Unidade III

Material de consulta organizado **por conteúdo e tipo de questão**, no mesmo estilo das fichas da unidade anterior. Os exemplos mostram a lógica, o código, os cuidados e os pontos que devem ser adaptados quando o enunciado muda.

## Guia visual

![Guia visual do projeto](guia.png)

A imagem `guia.png`, na raiz, resume as pastas e mostra como acessar os quatro textos por `Documentos/index.html`.

## Importar pelo terminal — salvar em Downloads

Os comandos abaixo baixam o repositório para **`Downloads/SystemWinPublic`**, em vez de usar a pasta em que o terminal foi aberto. Não é necessário editar o nome do usuário do computador. É preciso ter o **Git instalado** e acesso à internet para a primeira importação.

Repositório: **https://github.com/jpedro-io/SystemWinPublic**.

### Windows — PowerShell (recomendado)

Abra o **PowerShell** e cole:

```powershell
$downloads = (New-Object -ComObject Shell.Application).NameSpace('shell:Downloads').Self.Path
$destino = Join-Path $downloads 'SystemWinPublic'
git clone https://github.com/jpedro-io/SystemWinPublic.git "$destino"
if ($LASTEXITCODE -eq 0) { Set-Location $destino }
```

O Windows informa a localização real de Downloads, inclusive se ela tiver sido movida para outro disco ou local. O material ficará na subpasta **`SystemWinPublic`**, sem substituir os outros arquivos de Downloads. Esse bloco é para PowerShell, não para o Prompt de Comando (CMD).

### Linux — terminal

```bash
downloads="$(xdg-user-dir DOWNLOAD 2>/dev/null || true)"
if [ -z "$downloads" ] || [ "$downloads" = "$HOME" ]; then
  downloads="$HOME/Downloads"
fi
mkdir -p "$downloads"
git clone https://github.com/jpedro-io/SystemWinPublic.git "$downloads/SystemWinPublic" && cd "$downloads/SystemWinPublic"
```

Se disponível, o comando respeita a pasta de downloads configurada no sistema, mesmo com outro nome ou localização. Caso contrário, usa `Downloads` na pasta pessoal.

### Depois de importar

Abra a pasta **Downloads → SystemWinPublic**. Para acessar **todos os quatro documentos**, abra **`Documentos/index.html`** no navegador. As fichas de código ficam nas pastas por conteúdo e podem ser lidas em um editor de texto ou de Markdown.

**Já importou uma vez?** Não execute `git clone` novamente na mesma pasta. Entre na cópia existente pelo terminal e execute:

```bash
git pull
```

O Git não sobrescreve uma pasta de destino já preenchida ao tentar clonar. Se já existir uma pasta chamada `SystemWinPublic` com outros arquivos, escolha outro nome de destino ou outra pasta, sem apagar seu conteúdo.

Também é possível baixar o ZIP e extrair a pasta em Downloads, sem usar Git.

## Organização

```text
SystemWinPublic/
├── README.md
├── guia.png            resumo visual das pastas e dos documentos
├── ABB/                construção, percursos, remoções e seleção de grupos
├── AVL/                balanceamento, rotações, altura e contagens
├── ArvoreB/            ordem, inserção, divisão, empréstimo e fusão
├── ArvoreBMais/        folhas, separadores, inserção, remoção e desenhos
├── RubroNegra/         propriedades, cores e correções de inserção
├── ListaDinamica/      intercalação de duas listas ordenadas
└── Documentos/         textos institucionais em HTML, com pesquisa
```

**Os únicos arquivos na raiz são `README.md` e `guia.png`.** O pacote contém 25 fichas `.md`, 5 arquivos `.html` (quatro documentos e o índice) e a imagem do guia. Não há provas originais, PDFs, resoluções separadas por variante, pasta de códigos Java, arquivos compilados ou scripts de geração.

## Como usar as fichas

1. Identifique a estrutura e a operação pedidas no enunciado.
2. Abra a ficha correspondente na tabela abaixo, em um editor de texto ou leitor de Markdown.
3. Leia o resumo da lógica, o exemplo e o alerta **“ANTES DE USAR ESTE CÓDIGO”** antes de adaptar o trecho. O alerta indica nomes de variáveis e textos que podem ser personalizados sem alterar a operação.
4. Siga os comentários **`// 👉 TROQUE AQUI:`** para trocar nomes de classes, objetos, nós, métodos, atributos e condições.
5. Confira os avisos **`// ⚠️ NÃO ESQUEÇA:`**, especialmente sobre preservação de dados, referências de pai e atualização da raiz. Antes de usar como resposta, retire os comentários didáticos do modelo; se a atividade exigir comentários, produza suas próprias explicações. Personalizar nomes não substitui compreender e desenvolver a solução, e os elementos obrigatórios do enunciado devem ser mantidos.
6. Quando houver uma seção **“Base completa do exemplo”**, ela contém a estrutura e os auxiliares no próprio Markdown, sem depender de arquivos externos. Abra o bloco recolhível para consultar. Se o professor já fornecer a estrutura, aproveite apenas os métodos pedidos.

Os exemplos não exigem executar nada para serem consultados. Para testar uma base completa, copie o bloco Java para um arquivo com o nome da classe pública e compile com JDK 11 ou superior. Isso é opcional; não é necessário instalar Java para abrir as fichas ou os HTMLs.

### O que trocar quando o enunciado mudar?

| Se mudar… | Adapte… |
|---|---|
| Nome da classe da estrutura | Declaração, construtores e instanciações |
| Tipo do nó | `NoTriplo`, `No` e seus acessores |
| Nome da árvore ou lista | Atributos/variáveis como `raiz`, `arvore`, `listaA` e `listaB` |
| Nome do método | A assinatura e as chamadas correspondentes |
| Tipo do objeto armazenado | O campo `dado`, seu tipo e a comparação pelo atributo correto |
| Critério | Paridade, chave, atributo, direção da comparação, percurso ou filtro |
| Retorno exigido | Tipo da assinatura e o valor/objeto efetivamente retornado |

**Não troque tipos mecanicamente:** se `int` virar `Aluno`, compare a matrícula ou o atributo solicitado. Contadores, posições e alturas continuam sendo inteiros. Para conteúdo textual, use `equals`/`compareTo`, não `==` nem `<`/`>`.

## Índice das possíveis questões

### ABB

| O enunciado pede… | Abra |
|---|---|
| Montar uma árvore binária de pesquisa pela sequência | [Estrutura e inserção](ABB/EstruturaInsercao.md) |
| Pré-ordem, em-ordem ou pós-ordem | [Percursos](ABB/Percursos.md) |
| Remover usando o menor da subárvore direita | [Remover pelo sucessor](ABB/RemoverSucessor.md) |
| Remover usando o maior da subárvore esquerda | [Remover pelo predecessor](ABB/RemoverPredecessor.md) |
| Remover o k-ésimo e o j-ésimo de uma impressão | [Remover por posição do percurso](ABB/RemoverPorPosicaoDoPercurso.md) |
| Escolher o grupo por matrícula e deslocamento | [Selecionar grupo](ABB/SelecionarGrupoMatricula.md) |

### AVL

| O enunciado pede… | Abra |
|---|---|
| Explicar ou aplicar balanceamento e fator de balanço | [Estrutura e balanceamento](AVL/EstruturaBalanceamento.md) |
| Rotação simples à direita | [Rotação direita](AVL/RotacaoDireita.md) |
| Rotação simples à esquerda | [Rotação esquerda](AVL/RotacaoEsquerda.md) |
| Rotação dupla ED ou DE | [Rotações duplas](AVL/RotacoesDuplas.md) |
| Montar a AVL, informar raiz ou elemento do percurso | [Inserção e percursos](AVL/InsercaoPercursos.md) |
| Remover de uma AVL e rebalancear | [Remoção e rebalanceamento](AVL/RemocaoRebalanceamento.md) |
| Calcular a altura da árvore/subárvore | [Calcular altura](AVL/CalcularAltura.md) |
| Contar nós não folha ímpares | [Contar não folha ímpares](AVL/ContarNaoFolhaImpares.md) |
| Contar nós não folha pares | [Contar não folha pares](AVL/ContarNaoFolhaPares.md) |

### B, B+ e rubro-negra

| O enunciado pede… | Abra |
|---|---|
| Entender a ordem e os limites da árvore B | [Estrutura e ordem da B](ArvoreB/EstruturaOrdem.md) |
| Inserir e dividir nós da B | [Inserção e divisão](ArvoreB/InsercaoDivisao.md) |
| Excluir da B, emprestar ou fundir | [Remoção, empréstimo e fusão](ArvoreB/RemocaoEmprestimoFusao.md) |
| Entender índices, folhas e ordem da B+ | [Estrutura e ordem da B+](ArvoreBMais/EstruturaOrdem.md) |
| Inserir e dividir folhas/internos da B+ | [Inserção e divisão](ArvoreBMais/InsercaoDivisaoFolha.md) |
| Excluir da B+ e atualizar separadores | [Remoção e separadores](ArvoreBMais/RemocaoSeparadores.md) |
| Desenhar a B+ e mostrar cada operação | [Desenhar passo a passo](ArvoreBMais/DesenharPassoAPasso.md) |
| Propriedades e cores da rubro-negra | [Estrutura e regras](RubroNegra/EstruturaRegras.md) |
| Inserir e corrigir tio vermelho/preto | [Casos de inserção](RubroNegra/InsercaoCasos.md) |

### Lista dinâmica

| O enunciado pede… | Abra |
|---|---|
| Intercalar duas listas ordenadas em O(n+m), sem ordenar de novo | [Intercalação ordenada](ListaDinamica/IntercalaOrdenadas.md) |

## Documentos em HTML

**O arquivo `Documentos/index.html` abre a página de acesso a TODOS os quatro documentos.** Depois de importar ou extrair o projeto, abra esse arquivo no navegador e escolha o documento que deseja ler ou pesquisar. Cada texto possui sua própria barra de busca.

Abra **[Documentos/index.html — acessar todos os documentos](Documentos/index.html)**. Também é possível abrir cada documento diretamente:

- [Normas Acadêmicas do Ensino Superior — Resolução nº 23/2019](Documentos/normas-academicas.html).
- [Regulamento de Atividades Curriculares de Extensão](Documentos/atividades-curriculares-extensao.html).
- [Conhecimento prévio — regulamentação do art. 127, Resolução nº 153/2024](Documentos/conhecimento-previo-artigo-127.html).
- [Guarda religiosa — Instrução Normativa PROEN nº 03/2025](Documentos/guarda-religiosa.html).

### Pesquisa no texto

- Digite uma palavra, expressão ou identificação de artigo na barra superior.
- A pesquisa não diferencia maiúsculas/minúsculas nem acentos: `matricula` encontra `matrícula`.
- As ocorrências são destacadas; o contador indica a posição atual e o total.
- Use **↑ / ↓**, **Enter** ou **Shift+Enter** para navegar.
- Use **Limpar** ou **Esc** para retirar os destaques.
- **Ctrl+K** foca a barra de pesquisa.
- O índice de documentos filtra títulos/assuntos; a busca no texto completo fica dentro de cada documento.

Tudo funciona **offline**, sem servidor, instalações, fontes externas ou bibliotecas da internet. Extraia o ZIP antes de abrir os arquivos, para que os links relativos funcionem.

Se preferir abrir o índice pelo terminal, estando na raiz do projeto:

```powershell
# Windows (PowerShell)
Start-Process .\Documentos\index.html
```

```bash
# Linux
xdg-open Documentos/index.html
```

### Tratamento dos PDFs

Foram mantidos os textos normativos — artigos, incisos, parágrafos e referências — e retirados blocos de assinatura, autenticações eletrônicas, elementos de impressão e anexos que eram formulários para preencher. As **exigências de assinatura previstas nos artigos foram mantidas**, pois fazem parte das regras, assim como as referências aos anexos.

As notas específicas ficam em **“Sobre esta transcrição”**, dentro de cada HTML. Não há resumo, atualização automática nem consolidação das normas: trata-se do texto dos PDFs fornecidos, com espaços e quebras reorganizados para leitura, sem substituir os documentos oficiais.

## Cuidados que evitam erros

- **Posições começam em 1 no enunciado**, mas em 0 em arrays/List do Java.
- Capture as duas chaves do **mesmo percurso original** antes de iniciar as remoções.
- Sucessor = menor da direita; predecessor = maior da esquerda.
- ABB não rotaciona; AVL precisa rebalancear após as operações.
- Um nó **não folha** tem pelo menos um filho: use `||`, não `&&`.
- Neste material, altura(null) = −1 e altura(folha) = 0.
- Na B/B+, ordem m é o **máximo de filhos**, não o máximo de chaves.
- A B retira do filho a chave promovida; na folha B+, o separador é copiado e o dado permanece.
- As fichas declaram convenções de divisão/irmãos/RN que podem alterar o desenho. Compare com as regras dadas em aula; os exemplos não são um gabarito oficial único.
