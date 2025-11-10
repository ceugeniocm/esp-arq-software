
## 🏫 Desafio 01 — Sistema de Notas e Aprovação (Escola)

> Um sistema de gestão escolar precisa calcular a média final e a situação dos alunos em diferentes disciplinas, considerando as notas das provas e trabalhos.

Regras de negócio:
- Cada disciplina deve conter:
- nome da disciplina
- peso da prova
- peso do trabalho

Cada aluno deve ter:
- nome
- notas (prova e trabalho) para cada disciplina

A média final da disciplina deve ser calculada pela fórmula:
```
Média = (nota_prova * peso_prova + nota_trabalho * peso_trabalho) / (peso_prova + peso_trabalho)
```

A situação final deve ser:
- Aprovado se média ≥ 7
- Recuperação se 5 ≤ média < 7
- Reprovado se média < 5

### Requisitos:

- Retornar a situação final de cada aluno e a média em cada disciplina.
- Implementação orientada a objetos.
- Deve permitir a inclusão de novas regras de aprovação (ex: bônus por frequência).

### 📘 Design System

> Baseado nos requisitos definidos acima (Desafio 01 — Sistema de Notas e Aprovação)

### 1. Objetivos
- Fornecer uma linguagem visual e interativa consistente para telas e componentes do sistema de gestão escolar.
- Implementar as regras de negócio: exibir, validar e comunicar médias e situações (Aprovado/Recuperação/Reprovado), conforme pesos de prova e trabalho.
- Encapsular as regras de negócio em um módulo que possa ser reutilizável por outros componentes do sistema de gestão escolar.

### 2. Público-alvo e contextos de uso
- Professores: lançamento de notas e conferência de médias.
- Alunos/Responsáveis: visualização de médias e situação.

### 3. Arquitetura de camadas

```mermaid
flowchart TD
A("App") <-- Json --> C("Web-Server")
B("Browse") <-- HtML/CSS/JS --> C
C <--> G("Camada de Autorização/ACL")
F("Acesso aos dados") <--usuários --> D("SQL")
F("Acesso aos dados") <--notas--> J("NOSQL")
I("Camada lógica de aplicação")
G <--> I
I <--> F
```


### 4. Arquitetura Lógica

**Definição das Camadas**

```mermaid
flowchart TD
        A(["App / Browser"])
        B("Routes")
        C("Controller")
        D("Serviço")
        E("Camada de Leitura")
        G[("Banco de Dados")]
        H("Módulo de Cálculo de notas")
        I("Cache")
        A --> B
        B --> C
        C <--> D
        D <--> E
        E <--> H
        E <--> I
        D <--> H
        I <--> G
```



### 5. Camadas de autorização/ACL, Lógica de aplicação e acesso aos dados

O diagrama abaixo detalha o fluxo de acesso e operações do módulo de cálculo de notas, separando claramente as permissões de Aluno e Professor.

```mermaid
flowchart TD
  %% Lanes
  subgraph EDGE["Entrada / Autenticação"]
    A["Requisição HTTP"]
    DIR["Controller / Router"]
    B{"Autenticado?"}
    A --> DIR --> B
    B -- Não --> E401["401 Unauthorized"]
  end

  subgraph ACL["Autorização e Perfil (ACL)"]
    C{"Perfil"}
  end

  subgraph APP["Lógica de Aplicação"]
    OP{"Operação"}
    SA["Aluno: Consultar próprias notas"]
    SL["Professor: Consultar/Listar notas da turma"]
    VAL["Professor: Lançar/Atualizar entradas (notas, faltas, pesos, datas)"]
    SP["Professor: Gerir notas da(s) turma(s)"]
    CALC["Módulo de Cálculo de Notas\n(médias, pesos, arredondamento, regras de aprovação)"]
  end

  subgraph DATA["Acesso aos Dados"]
    L1["Leitura: Notas do aluno"]
    RL["Leitura: Notas dos alunos da turma"]
    CH["Cache"]
    PERS["Persistência: Operações de escrita"]
    DB[("Banco de Dados")]
  end

  subgraph OUT["Saída"]
    OUT1["200 OK (JSON: notas do aluno)"]
    OUT2["200 OK (JSON: notas da turma)"]
    OUT3["200/201 (JSON: confirmação de escrita)"]
  end

  %% Main flow
  B -- Sim --> C
  C -- Aluno --> SA
  C -- Professor --> SP
  SP --> OP

  %% Leituras (read-only)
  SA --> CALC
  OP --> SL
  SL --> CALC

  CALC --> L1
  CALC --> RL

  CH --> L1
  CH --> RL
  CALC --> OUT1
  CALC --> OUT2

  %% Escritas (write)
  OP --> VAL
  VAL --> PERS
  PERS --> DB
  DB --> CH
  VAL --> OUT3
```

#### Observações
- Aluno: somente leitura das próprias notas; nenhuma operação de escrita. 
- Professor: pode listar, lançar e atualizar notas dos alunos de turmas às quais possui vínculo. 
- Performance: leituras preferem Cache; escritas invalidam/atualizam o Cache. 
- Segurança: todas as rotas passam por Autenticação (JWT/OAuth) e verificação de ACL (owner/vínculo de turma).


### 6. Módulo de Cálculo de Notas

```mermaid
flowchart TD
  IN(["Entradas: aluno (faltas, notas das provas e trabalhos), disciplina (peso da prova, peso do trabalho)"])
  IN --> VAL{"Validação básica"}
  VAL -- inválido --> ERR(["4xx (dados ausentes/fora da faixa)"])
  VAL -- ok --> FALTAS{"Reprovação por falta?"}
  FALTAS -- sim --> RPF["Status: Reprovado por falta"]
  FALTAS -- não --> BONUS["Aplicar bônus (opcional)"]
  BONUS --> MED["Calcular média (pesos) e arredondar"]
  MED --> TH{"Nota Média?"}
  TH -- ≥ 7 --> APR["Aprovado"]
  TH -- 5 ≤ x < 7 --> REC["Recuperação"]
  TH -- < 5 --> REP["Reprovado"]

  APR --> OUT
  REC --> OUT
  REP --> OUT
  RPF --> OUT

  OUT(["Saída: 200 OK (JSON): { média, status}"])
```

#### Observações
- "Validação básica" cobre: presença de notas/pesos, faixa 0..10 para notas, pesos ≥ 0 e soma de pesos > 0.
- “Calcular média (pesos) e arredondar” já considera valor ponderado e aplica arredondamento.
- Regras: Reprovação por faltas; bônus é opcional.
- A média final da disciplina deve ser calculada pela fórmula:
>Média = (nota_prova * peso_prova + nota_trabalho * peso_trabalho) / (peso_prova + peso_trabalho)

