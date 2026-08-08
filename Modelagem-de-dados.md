# Modelagem de Dados

## Visão geral

O Verilo Simulator trabalha principalmente com dados temporários de uma sessão de processamento. Não há necessidade de banco de dados relacional no fluxo principal: fontes, artefatos e resultados são armazenados em uma pasta exclusiva até a exclusão da sessão.

Os principais conceitos são:

- `SESSAO_PROJETO`;
- `ARQUIVO_VERILOG`;
- `NETLIST`;
- `MODULO`;
- `SINAL`;
- `SIMULACAO`;
- `MUDANCA_SINAL`;
- `SELECAO_VISUALIZACAO`.

`SELECAO_VISUALIZACAO` representa estado mantido no frontend. Os demais conceitos são derivados dos arquivos enviados, da netlist do Yosys e do VCD produzido pelo Icarus Verilog.

---

## Diagrama de dados

```mermaid
erDiagram
    SESSAO_PROJETO ||--|{ ARQUIVO_VERILOG : contem
    SESSAO_PROJETO ||--o| NETLIST : produz
    SESSAO_PROJETO ||--o| SIMULACAO : executa
    NETLIST ||--|{ MODULO : descreve
    MODULO ||--o{ SINAL : declara
    SIMULACAO ||--|{ MUDANCA_SINAL : registra
    SINAL ||--o{ MUDANCA_SINAL : possui
    SIMULACAO ||--o| SELECAO_VISUALIZACAO : permite
    SELECAO_VISUALIZACAO }o--|{ SINAL : seleciona

    SESSAO_PROJETO {
        string project_id PK
        string diretorio
        string status
        datetime criado_em
    }

    ARQUIVO_VERILOG {
        string caminho PK
        string project_id FK
        string extensao
        boolean testbench
    }

    NETLIST {
        string project_id PK, FK
        string arquivo_estrutura
        string arquivo_relatorio
    }

    MODULO {
        string referencia PK
        string nome
        string tipo
    }

    SINAL {
        string referencia PK
        string modulo_referencia FK
        string nome
        string tipo
        int largura
    }

    SIMULACAO {
        string project_id PK, FK
        string timescale
        number inicio
        number fim
        string arquivo_vcd
    }

    MUDANCA_SINAL {
        string sinal_referencia FK
        number instante
        string valor
    }

    SELECAO_VISUALIZACAO {
        number instante_inicial
        number instante_final
    }
```

---

## Entidades e atributos

### SESSAO_PROJETO

Representa o ambiente temporário criado para um upload.

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---:|---|
| `project_id` | STRING | Sim | Identificador único retornado pelo upload. |
| `diretorio` | PATH | Sim | Caminho da pasta temporária no volume compartilhado. |
| `status` | STRING | Sim | Estado atual do processamento. |
| `criado_em` | DATETIME | Sim | Momento de criação da sessão. |

#### Restrições

- `project_id` deve identificar uma pasta dentro de `runs/run_<uuid>`;
- caminhos absolutos e componentes `..` não são permitidos;
- cada sessão deve possuir uma pasta raiz exclusiva;
- a exclusão deve ocorrer sempre a partir da pasta raiz da sessão.

---

### ARQUIVO_VERILOG

Representa um arquivo fonte encontrado no conteúdo descompactado.

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---:|---|
| `caminho` | STRING | Sim | Caminho relativo do arquivo dentro do projeto. |
| `project_id` | STRING | Sim | Sessão à qual o arquivo pertence. |
| `extensao` | STRING | Sim | Extensão `.v` ou `.sv`. |
| `testbench` | BOOLEAN | Sim | Indica se o arquivo deve ser tratado como testbench. |

#### Restrições

- o caminho deve permanecer dentro da pasta da sessão;
- ao menos um arquivo `.v` ou `.sv` deve existir;
- testbenches participam da simulação, mas devem ser excluídos da síntese;
- nomes repetidos são permitidos somente quando os caminhos relativos forem diferentes.

---

### NETLIST

Representa a estrutura sintetizada pelo Yosys.

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---:|---|
| `project_id` | STRING | Sim | Sessão de origem. |
| `arquivo_estrutura` | PATH | Sim | Caminho do JSON estrutural gerado. |
| `arquivo_relatorio` | PATH | Não | Caminho do relatório estatístico do Yosys. |
| `modules` | OBJECT | Sim | Módulos, portas, células e conexões da netlist. |

O formato detalhado de `modules` segue a saída JSON do Yosys. Cada módulo pode conter atributos, portas, células, memórias e nomes de rede.

---

### MODULO

Representa um módulo ou escopo hierárquico do projeto.

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---:|---|
| `referencia` | STRING | Sim | Nome hierárquico completo e único. |
| `nome` | STRING | Sim | Nome local do módulo ou escopo. |
| `tipo` | STRING | Sim | Tipo identificado na netlist ou no VCD. |
| `filhos` | STRING[] | Não | Referências dos escopos subordinados. |

Um mesmo nome local pode aparecer em pontos diferentes da hierarquia. Por isso, `referencia` deve ser usada como identificador.

---

### SINAL

Representa um fio, porta, registrador ou variável disponível para inspeção.

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---:|---|
| `referencia` | STRING | Sim | Nome hierárquico completo do sinal. |
| `modulo_referencia` | STRING | Sim | Escopo ao qual o sinal pertence. |
| `nome` | STRING | Sim | Nome local do sinal. |
| `tipo` | STRING | Sim | Tipo VCD, como `wire`, `reg` ou equivalente. |
| `largura` | INTEGER | Sim | Quantidade de bits do sinal. |

#### Restrições

- a largura deve ser maior que zero;
- a referência completa deve ser única dentro da simulação;
- valores podem conter `0`, `1`, `x` e `z`, respeitando a largura declarada;
- um sinal só pode ser selecionado quando estiver presente no resultado da simulação.

---

### SIMULACAO

Representa metadados e resultados de uma execução do testbench.

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---:|---|
| `project_id` | STRING | Sim | Sessão simulada. |
| `timescale` | OBJECT | Sim | Escala e unidade temporal declaradas no VCD. |
| `inicio` | NUMBER | Sim | Primeiro instante registrado. |
| `fim` | NUMBER | Sim | Último instante registrado. |
| `arquivo_vcd` | PATH | Sim | Arquivo bruto produzido pela simulação. |
| `timeline` | OBJECT | Sim | Mudanças de sinais agrupadas por instante. |

Exemplo simplificado:

```json
{
  "metadata": {
    "timescale": "1 ns",
    "begintime": 0,
    "endtime": 100
  },
  "timeline": {
    "0": {
      "top.clk": "0",
      "top.data": "0000"
    },
    "5": {
      "top.clk": "1"
    },
    "10": {
      "top.clk": "0",
      "top.data": "0001"
    }
  }
}
```

---

### MUDANCA_SINAL

Representa um evento no qual o valor de um sinal foi atualizado.

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---:|---|
| `sinal_referencia` | STRING | Sim | Sinal alterado. |
| `instante` | NUMBER | Sim | Tempo da mudança na unidade do VCD. |
| `valor` | STRING | Sim | Novo valor lógico do sinal. |

A ausência de um sinal em determinado instante significa que seu valor não mudou naquele momento. Para obter o valor corrente, deve ser considerada sua mudança mais recente.

---

### SELECAO_VISUALIZACAO

Representa os filtros escolhidos pelo usuário no frontend.

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---:|---|
| `sinais` | STRING[] | Sim | Referências dos sinais selecionados. |
| `instante_inicial` | NUMBER | Sim | Início do intervalo exibido. |
| `instante_final` | NUMBER | Sim | Fim do intervalo exibido. |

#### Restrições

- deve existir ao menos um sinal selecionado;
- `instante_inicial` deve ser menor ou igual a `instante_final`;
- o intervalo deve estar contido entre `SIMULACAO.inicio` e `SIMULACAO.fim`;
- sinais selecionados devem pertencer à simulação ativa.

---

## Relacionamentos e cardinalidades

### Sessão e arquivos

```text
SESSAO_PROJETO 1 ----- N ARQUIVO_VERILOG
```

Uma sessão contém um ou mais arquivos Verilog. Cada arquivo pertence a uma única sessão.

### Sessão e netlist

```text
SESSAO_PROJETO 1 ----- 0..1 NETLIST
```

A netlist existe somente após uma síntese bem-sucedida. Uma nova síntese da mesma sessão substitui os artefatos anteriores.

### Sessão e simulação

```text
SESSAO_PROJETO 1 ----- 0..1 SIMULACAO
```

O resultado existe somente após uma simulação bem-sucedida. Uma nova execução pode substituir VCD e timeline anteriores.

### Módulo e sinais

```text
MODULO 1 ----- N SINAL
```

Um módulo ou escopo pode declarar vários sinais. Cada sinal é identificado dentro de uma hierarquia.

### Sinal e mudanças

```text
SINAL 1 ----- N MUDANCA_SINAL
```

Um sinal pode mudar várias vezes. Cada mudança associa um instante a um novo valor.

---

## Persistência dos artefatos

Estrutura prevista para uma sessão:

```text
/verilog_code/runs/run_<uuid>/
├── src/ ou arquivos enviados
├── estrutura.json       # Netlist produzida pelo Yosys
├── relatorio.txt        # Estatísticas da síntese
├── simulacao.vcd        # Mudanças de sinais produzidas pelo Icarus
└── ciclos.json          # VCD convertido para consumo do frontend
```

O sistema pode preservar a organização original do ZIP. Nomes dos arquivos gerados podem variar conforme scripts de execução, mas todos devem permanecer dentro da pasta raiz da sessão.

---

## Restrições de integridade

1. Toda sessão deve possuir identificador único.
2. Todo caminho processado deve permanecer dentro da pasta da sessão.
3. Todo projeto deve possuir ao menos um arquivo `.v` ou `.sv`.
4. A síntese deve ignorar arquivos identificados como testbench.
5. Todo resultado de netlist deve estar associado à sessão que o produziu.
6. Todo resultado de simulação deve estar associado à sessão que o produziu.
7. O início da simulação deve ser menor ou igual ao fim.
8. Toda mudança deve referenciar um sinal existente.
9. Mudanças de cada sinal devem ser ordenadas por instante.
10. O intervalo visualizado deve respeitar os limites da simulação.
11. Uma sessão não pode acessar artefatos de outra sessão.
12. A exclusão deve remover todos os artefatos derivados do upload.

---

## Decisões de modelagem

### Persistência temporária em arquivos

O fluxo principal não utiliza banco de dados. A decisão é adequada porque os dados são produzidos por ferramentas externas, possuem vida útil limitada e já existem naturalmente como arquivos Verilog, JSON e VCD.

Essa abordagem:

- simplifica o processamento pelas ferramentas de hardware;
- evita duplicar grandes timelines em tabelas relacionais;
- facilita a exclusão integral da sessão;
- mantém entrada e saída disponíveis no mesmo volume dos containers.

### Identificação por UUID

Cada upload cria uma pasta `run_<uuid>`. O UUID reduz colisões entre execuções simultâneas e evita identificadores sequenciais previsíveis.

### Timeline esparsa

A timeline armazena somente mudanças de valor, não o valor de todos os sinais em todos os instantes. Isso reduz o volume dos dados, principalmente para simulações longas.

Para consultar um sinal em um instante sem evento próprio, o sistema usa o último valor registrado antes desse instante.

### Referência hierárquica dos sinais

Sinais são identificados pelo caminho hierárquico completo, por exemplo:

```text
top.cpu.ula.resultado
```

Essa decisão evita ambiguidades quando módulos diferentes possuem sinais com o mesmo nome local.

### Seleção mantida no frontend

Sinais escolhidos e intervalo temporal são estado de apresentação. Não precisam ser persistidos no servidor durante o fluxo inicial. Caso futuramente existam contas de usuário, projetos salvos ou compartilhamento de análises, essa seleção poderá ser armazenada.

### Exclusão da sessão

A unidade de exclusão é a pasta raiz `run_<uuid>`, não cada arquivo individual. Isso reduz o risco de deixar executáveis, relatórios ou resultados residuais no servidor.

---

## Resumo da modelagem

O modelo utiliza:

- sessões temporárias identificadas por UUID;
- arquivos Verilog como entrada;
- netlist JSON como resultado do Yosys;
- VCD como resultado bruto do Icarus Verilog;
- timeline JSON esparsa para consumo do frontend;
- referências hierárquicas para identificar sinais;
- seleção de sinais e intervalo mantidos no estado da interface;
- exclusão integral dos artefatos ao encerrar a sessão.
