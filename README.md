# 🌳 Estruturas de Dados II — Implementação de Árvores Balanceadas

Projeto acadêmico desenvolvido na disciplina de **Estrutura de Dados II**, contendo a implementação em **Java** de três estruturas de árvores balanceadas amplamente utilizadas em sistemas de banco de dados, sistemas de arquivos e indexação de dados:

- **Árvore B**
- **Árvore B+**
- **Árvore Rubro-Negra**

Cada implementação possui operações completas de **inserção**, **remoção**, **busca** e **impressão** da estrutura, com mensagens informativas sobre o balanceamento realizado em cada operação.

---

## 👥 Integrantes

| Nome | GitHub |
|------|--------|
| Lucas Mendes | — |
| Jhonatan Zago | — |

---

## 🛠️ Tecnologias Utilizadas

- **Linguagem:** Java 17
- **IDE:** IntelliJ IDEA
- **Paradigma:** Orientação a Objetos
- **Sem dependências externas** — apenas a biblioteca padrão do Java (`java.util`)

---

## 📂 Estrutura do Projeto

```
Estrutura-de-Dados-II/
│
├── ArvoreB/
│   └── src/
│       ├── ArvoreB.java       # Implementação da Árvore B
│       ├── NoB.java           # Estrutura do nó da Árvore B
│       └── Main.java          # Classe de teste
│
├── ArvoreB+/
│   └── src/
│       ├── BPlusTree.java     # Implementação da Árvore B+
│       ├── Node.java          # Classe abstrata base do nó
│       ├── InternalNode.java  # Nó interno (apenas roteamento)
│       ├── LeafNode.java      # Nó folha (dados + encadeamento)
│       └── Main.java          # Classe de teste
│
└── ArvoreRubroNegra/
    └── src/
        ├── ArvoreRubroNegra.java  # Implementação da Rubro-Negra
        ├── No.java                # Nó com cor (VERMELHO/PRETO)
        └── Main.java              # Classe de teste
```

---

## 🌲 1. Árvore B

A **Árvore B** é uma estrutura auto-balanceada e generalização da árvore binária de busca, onde cada nó pode ter múltiplos filhos. É a base de muitos sistemas de banco de dados e de arquivos (como NTFS e ext4).

### Características

- Ordem configurável (no projeto, foi utilizada **ordem 4**)
- Todos os nós folha estão no mesmo nível (árvore **perfeitamente balanceada em altura**)
- Cada nó armazena entre `⌈ordem/2⌉ - 1` e `ordem - 1` chaves
- Operações em tempo **O(log n)**

### Operações implementadas

| Operação | Método | Descrição |
|----------|--------|-----------|
| Inserção | `inserir(int valor)` | Insere uma chave, realizando split de nós cheios |
| Remoção | `remover(int valor)` | Remove uma chave, realizando merge/redistribuição quando necessário |
| Impressão | `imprimir()` | Mostra a árvore por nível |

### Detalhes do balanceamento

- **Inserção:** Quando um nó atinge o máximo de chaves, é realizado um **split** — a chave do meio sobe para o pai e o nó é dividido em dois.
- **Remoção:** Em caso de underflow (nó com menos chaves que o mínimo), são aplicadas três estratégias na seguinte ordem:
    1. **Redistribuição com irmão à esquerda**
    2. **Redistribuição com irmão à direita**
    3. **Merge (fusão)** com um dos irmãos
- Remoção de chave em nó interno usa **predecessor** ou **sucessor** para preservar a propriedade da árvore.

---

## 🌳 2. Árvore B+

A **Árvore B+** é uma variação da Árvore B onde **todos os dados ficam nas folhas**, e os nós internos servem apenas como índice/roteamento. Além disso, as folhas são **encadeadas em lista ligada**, permitindo consultas por intervalo extremamente eficientes — característica fundamental em SGBDs como **MySQL (InnoDB)** e **PostgreSQL**.

### Características

- **Ordem 4** (configurada via constante `ORDER`)
- **Todas as chaves de dados residem nas folhas**
- Nós internos contêm apenas chaves de roteamento (sem dados associados)
- Folhas formam uma **lista ligada ordenada** (campo `next`)
- Suporte nativo a **consulta por intervalo** (`rangeQuery`)

### Operações implementadas

| Operação | Método | Descrição |
|----------|--------|-----------|
| Inserção | `insert(int key)` | Insere a chave sempre em uma folha, com split se necessário |
| Remoção | `delete(int key)` | Remove e atualiza chaves de roteamento dos pais |
| Consulta por intervalo | `rangeQuery(int start, int end)` | Retorna todas as chaves entre `start` e `end` percorrendo as folhas |
| Visualização do encadeamento | `printLeafLinks()` | Mostra a lista ligada das folhas |

### Detalhes do balanceamento

- **Inserção:**
    - Sempre realizada em uma folha localizada via `findLeaf`.
    - Em caso de overflow, a folha é dividida e a **primeira chave da nova folha** é promovida ao pai (sem ser removida da folha — diferente da Árvore B).
- **Remoção:**
    - Após remover, as chaves de roteamento dos pais são atualizadas via `updateParentKeys`.
    - Caso ocorra underflow, há tentativa de redistribuição com irmãos e, em última instância, merge.
- **Vantagem para consulta por intervalo:** o encadeamento das folhas evita ter que voltar à raiz, basta percorrer a lista ligada.

---

## 🔴⚫ 3. Árvore Rubro-Negra

A **Árvore Rubro-Negra** é uma árvore binária de busca **auto-balanceada** em que cada nó possui uma cor (vermelho ou preto), garantindo que a altura nunca seja superior a `2 * log(n+1)`. É a estrutura usada internamente em `TreeMap` e `TreeSet` do Java, e também em `std::map` do C++.

### Propriedades fundamentais (invariantes)

1. Todo nó é **VERMELHO** ou **PRETO**.
2. A raiz é sempre **PRETA**.
3. Toda folha (representada pelo nó sentinela `NIL`) é **PRETA**.
4. Se um nó é **VERMELHO**, ambos os filhos são **PRETOS** (não há dois vermelhos consecutivos).
5. Todo caminho da raiz até as folhas contém o **mesmo número de nós pretos** (altura preta uniforme).

### Operações implementadas

| Operação | Método | Descrição |
|----------|--------|-----------|
| Inserção | `inserir(int valor)` | Insere e corrige a árvore via recoloração e rotações |
| Remoção | `remover(int valor)` | Remove o valor e corrige eventuais violações |
| Impressão | `imprimir()` | Exibe a árvore com indentação e cor dos nós |

### Detalhes do balanceamento

A implementação utiliza um nó sentinela `NIL` (preto) para simplificar o tratamento de casos limítrofes (em vez de checar `null` constantemente).

- **Inserção:** O novo nó é sempre inserido como **vermelho**, e a função `corrigirInsercao` trata os casos:
    - **Caso 1:** Tio é vermelho → recoloração
    - **Caso 2:** Tio é preto e nó é filho "interno" → rotação para transformar em caso 3
    - **Caso 3:** Tio é preto e nó é filho "externo" → rotação + recoloração

- **Remoção:** Implementa o procedimento clássico de **transplante** + correção. A função `corrigirRemocao` trata 4 casos clássicos baseados na cor do irmão e de seus filhos, com logs informativos no console (`Caso 1`, `Caso 2`, `Caso 3`, `Caso 4`).

---

## ▶️ Como Executar

### Pré-requisitos

- **JDK 17** ou superior instalado
- **IntelliJ IDEA** (ou qualquer IDE Java) — opcional

### Executando pelo IntelliJ

1. Abra o IntelliJ IDEA.
2. Selecione `File > Open` e escolha a pasta de uma das árvores (`ArvoreB`, `ArvoreB+` ou `ArvoreRubroNegra`).
3. Aguarde a indexação do projeto.
4. Abra o arquivo `Main.java` da pasta `src/`.
5. Clique no botão **Run** (▶️) ao lado do `public static void main`.

### Executando pelo terminal

```bash
# Acesse a pasta de uma das árvores
cd ArvoreB/src

# Compile
javac *.java

# Execute
java Main
```

---

## 🧪 Exemplos de Saída

### Árvore B

```
INSERINDO:
Inserindo 1
Inserindo 3
Inserindo 7
...

ÁRVORE INICIAL:
Nível 0 -> [10, 17]
Nível 1 -> [3, 5, 7]
Nível 1 -> [12, 14, 15]
Nível 1 -> [19, 22, 25]
...

======================
REMOVENDO 6
Remoção 6: folha sem underflow
...
```

### Árvore B+

```
ANTES DAS REMOÇÕES:
[1, 2, 3, 4, 5, ..., 30]

=== ENCADEAMENTO DAS FOLHAS ===
Folha [1, 2] -> [3, 4]
Folha [3, 4] -> [5, 6]
Folha [5, 6] -> [7, 8]
...
```

### Árvore Rubro-Negra

```
ÁRVORE INICIAL:
R----10(PRETO)
     L----7(VERMELHO)
     |    L----3(PRETO)
     |    R----8(PRETO)
     R----18(VERMELHO)
          L----11(PRETO)
          R----22(PRETO)
               R----26(VERMELHO)

====================
Removendo: 18
Caso 4
...
```

---

## 📊 Comparativo das Estruturas

| Característica | Árvore B | Árvore B+ | Rubro-Negra |
|----------------|----------|-----------|-------------|
| Tipo | Multi-caminho | Multi-caminho | Binária |
| Dados nos nós internos | ✅ Sim | ❌ Não | ✅ Sim |
| Folhas encadeadas | ❌ Não | ✅ Sim | ❌ Não |
| Consulta por intervalo eficiente | ⚠️ Média | ✅ Excelente | ⚠️ Média |
| Complexidade (busca/inserção/remoção) | O(log n) | O(log n) | O(log n) |
| Uso comum | Sistemas de arquivos | Bancos de dados (SGBDs) | TreeMap, std::map |

---

## 📚 Conceitos Estudados

- Algoritmos de balanceamento (rotações, recoloração, splits e merges)
- Propriedades invariantes de árvores balanceadas
- Diferença entre estruturas multi-caminho e binárias
- Aplicações práticas em SGBDs, sistemas de arquivos e bibliotecas padrão
- Análise de complexidade assintótica

---

## 📝 Licença

Projeto de uso acadêmico, desenvolvido para fins de estudo na disciplina de **Estrutura de Dados II**.

---

> Desenvolvido por **Lucas Mendes** e **Jhonatan Zago** 🚀