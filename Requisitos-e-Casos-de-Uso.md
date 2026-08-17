# Requisitos e Casos de Uso

## Requisitos

### Requisitos funcionais

#### Projeto Verilog

**RF01 - Enviar projeto**

O sistema deve permitir que o usuário envie um arquivo ZIP contendo uma pasta de projeto com arquivos Verilog (`.v`) ou SystemVerilog (`.sv`).

**RF02 - Validar projeto**

O sistema deve validar o formato, o tamanho e o conteúdo básico do arquivo enviado antes de iniciar o processamento.

**RF03 - Criar sessão isolada**

O sistema deve extrair cada projeto em uma pasta temporária exclusiva e retornar um identificador de sessão (`project_id`).

#### Mapeamento de hardware

**RF04 - Mapear hardware**

O sistema deve permitir que o usuário escolha um arquivo pai entre as fontes sintetizáveis e solicite sua síntese e seu mapeamento com o Yosys. Os demais arquivos sintetizáveis devem ser considerados componentes utilizados pelo arquivo pai.

**RF05 - Consultar estrutura mapeada**

O sistema deve apresentar a netlist gerada, incluindo, quando disponíveis:

- módulos;
- células ou componentes;
- portas de entrada e saída;
- fios e conexões;
- largura dos sinais.

#### Simulação

**RF06 - Simular execução**

O sistema deve compilar e executar o projeto com o Icarus Verilog, considerando os arquivos de testbench enviados.

**RF07 - Processar mudanças dos sinais**

O sistema deve processar o arquivo VCD gerado e disponibilizar:

- escala de tempo;
- instante inicial;
- instante final;
- módulos e escopos;
- sinais encontrados;
- mudanças de valor organizadas por instante.

#### Visualização temporal

**RF08 - Selecionar sinais**

O sistema deve permitir que o usuário escolha um ou mais fios, registradores, portas ou sinais disponíveis para visualização.

**RF09 - Definir intervalo de tempo**

O sistema deve permitir que o usuário informe o instante inicial e o instante final da análise, respeitando os limites da simulação.

**RF10 - Visualizar mudanças dos sinais**

O sistema deve exibir o valor inicial e todas as mudanças dos sinais selecionados dentro do intervalo definido pelo usuário.

**RF11 - Navegar pela simulação**

O sistema deve permitir avançar e retroceder entre instantes ou ciclos disponíveis e atualizar a visualização dos sinais.

#### Sessão e erros

**RF12 - Apresentar logs e erros**

O sistema deve informar falhas de validação, síntese, compilação e simulação, apresentando detalhes suficientes para correção do projeto.

**RF13 - Excluir sessão**

O sistema deve permitir a remoção dos arquivos temporários associados ao projeto enviado.

---

## Regras de negócio

**RN01 - Formato do upload**

Somente arquivos ZIP devem ser aceitos pelo fluxo de upload. O conteúdo descompactado deve respeitar o limite de tamanho configurado pelo sistema.

**RN02 - Segurança da extração**

Nenhum item do ZIP pode ser extraído fora da pasta temporária criada para a sessão. Entradas com tentativa de travessia de diretório devem causar a rejeição completa do upload.

**RN03 - Identificação da sessão**

Cada upload deve gerar um identificador único. Operações de síntese, simulação e exclusão devem aceitar somente projetos localizados em `runs/run_<uuid>`.

**RN04 - Arquivos aceitos**

O projeto deve possuir ao menos um arquivo `.v` ou `.sv`. Arquivos de testbench devem participar da simulação, mas não devem compor a síntese do circuito principal.

**RN05 - Pré-condição do mapeamento**

O mapeamento só pode ser executado para uma sessão válida e existente. O usuário deve selecionar como arquivo pai um arquivo `.v` ou `.sv` sintetizável, que definirá o circuito principal a ser mapeado. O Yosys deve receber também os demais arquivos sintetizáveis para resolver os componentes instanciados pelo arquivo pai e identificar seu módulo de topo.

**RN06 - Pré-condição da simulação**

A simulação só pode ser executada para uma sessão válida que contenha fontes compiláveis e um testbench capaz de finalizar a execução e produzir um VCD.

**RN07 - Resultado do mapeamento**

O resultado do mapeamento deve indicar sucesso ou falha e incluir os logs do Yosys. Quando bem-sucedido, deve fornecer uma netlist estruturada.

**RN08 - Resultado da simulação**

O resultado deve indicar sucesso ou falha e incluir os logs do Icarus Verilog. Quando bem-sucedido, deve fornecer metadados, escopos, sinais e timeline.

**RN09 - Intervalo temporal válido**

O instante inicial deve ser menor ou igual ao instante final. Ambos devem estar entre o início e o fim registrados no VCD.

**RN10 - Seleção válida de sinais**

Somente sinais presentes nos escopos retornados pela simulação podem ser selecionados. Sinais homônimos devem ser identificados por sua referência hierárquica completa.

**RN11 - Valor no início do intervalo**

Quando um sinal não mudar exatamente no instante inicial escolhido, a visualização deve considerar seu último valor conhecido antes do início do intervalo.

**RN12 - Unidade de tempo**

Instantes devem ser interpretados conforme a escala de tempo declarada no VCD. A interface deve apresentar a unidade usada pela simulação.

**RN13 - Isolamento entre projetos**

Uma sessão não pode ler, alterar ou excluir arquivos pertencentes a outra sessão.

**RN14 - Dados temporários**

Arquivos enviados e artefatos gerados são temporários. A exclusão da sessão deve remover fontes extraídos, relatórios, netlists, executáveis, VCDs e JSONs derivados.

---

## Estados previstos

### Status da sessão

```text
IDLE
UPLOADING
UPLOADED
SYNTHESIZING
SYNTHESIZED
SIMULATING
SIMULATED
ERROR
```

- `IDLE`: nenhum projeto ativo;
- `UPLOADING`: upload e validação em andamento;
- `UPLOADED`: projeto disponível para processamento;
- `SYNTHESIZING`: Yosys em execução;
- `SYNTHESIZED`: netlist disponível;
- `SIMULATING`: Icarus Verilog em execução;
- `SIMULATED`: sinais e timeline disponíveis;
- `ERROR`: uma etapa falhou e requer correção ou nova tentativa.

---

# Casos de Uso

## UC01 - Enviar Projeto

**Ator:** Usuário

**Descrição:** Permite enviar um projeto compactado para criar uma sessão de síntese e simulação.

```mermaid
flowchart TD
    A[Usuário acessa a área de upload] --> B[Seleciona um arquivo ZIP]
    B --> C[Confirma o envio]
    C --> D{Arquivo e tamanho válidos?}
    D -- Não --> E[Sistema informa o erro]
    E --> B
    D -- Sim --> F[Sistema cria pasta exclusiva]
    F --> G{Conteúdo pode ser extraído com segurança?}
    G -- Não --> H[Sistema remove a pasta e rejeita o upload]
    G -- Sim --> I{Existem arquivos Verilog?}
    I -- Não --> H
    I -- Sim --> J[Sistema retorna o project_id]
    J --> K[Sistema habilita síntese e simulação]
```

---

## UC02 - Mapear Hardware

**Ator:** Usuário

**Pré-condição:** deve existir uma sessão com projeto válido.

**Descrição:** Permite escolher um arquivo pai, executa o Yosys sobre sua hierarquia e apresenta a estrutura lógica obtida. Os demais arquivos sintetizáveis são utilizados como componentes do circuito principal.

```mermaid
flowchart TD
    A[Usuário solicita o mapeamento] --> B[Sistema valida o project_id]
    B --> C[Sistema localiza arquivos sintetizáveis]
    C --> D[Usuário escolhe o arquivo pai]
    D --> E{Arquivo pai é válido?}
    E -- Não --> F[Sistema solicita outra seleção]
    F --> D
    E -- Sim --> G[Sistema executa o Yosys com o arquivo pai e seus componentes]
    G --> H{Síntese concluída?}
    H -- Não --> I[Sistema apresenta logs e erros]
    H -- Sim --> J[Yosys gera relatório e estrutura.json]
    J --> K[Sistema processa a netlist]
    K --> L[Sistema exibe módulos, componentes e conexões]
```

---

## UC03 - Simular Projeto

**Ator:** Usuário

**Pré-condição:** deve existir uma sessão com fontes e testbench válidos.

**Descrição:** Compila e executa o projeto com Icarus Verilog e transforma o VCD em dados estruturados.

```mermaid
flowchart TD
    A[Usuário solicita a simulação] --> B[Sistema valida a sessão]
    B --> C[Sistema localiza fontes e testbench]
    C --> D[Icarus compila o projeto]
    D --> E{Compilação concluída?}
    E -- Não --> F[Sistema apresenta os erros de compilação]
    E -- Sim --> G[Icarus executa o testbench]
    G --> H{Execução produziu VCD?}
    H -- Não --> I[Sistema informa falha na simulação]
    H -- Sim --> J[Sistema processa metadados, escopos e timeline]
    J --> K[Sistema disponibiliza os sinais para seleção]
```

---

## UC04 - Selecionar Sinais

**Ator:** Usuário

**Pré-condição:** a simulação deve ter sido concluída.

**Descrição:** Permite selecionar os sinais que serão acompanhados na visualização temporal.

```mermaid
flowchart TD
    A[Usuário acessa os sinais da simulação] --> B[Sistema exibe módulos e escopos]
    B --> C[Usuário expande um escopo]
    C --> D[Seleciona fios, portas ou registradores]
    D --> E{Seleção contém ao menos um sinal?}
    E -- Não --> F[Sistema solicita a seleção de um sinal]
    E -- Sim --> G[Sistema adiciona os sinais à visualização]
```

---

## UC05 - Definir Intervalo e Visualizar Mudanças

**Ator:** Usuário

**Pré-condições:**

- a simulação deve ter sido concluída;
- deve existir ao menos um sinal selecionado.

**Descrição:** Exibe os valores e mudanças dos sinais selecionados dentro do intervalo definido.

```mermaid
flowchart TD
    A[Usuário informa início e fim] --> B{Intervalo está nos limites da simulação?}
    B -- Não --> C[Sistema informa os limites válidos]
    C --> A
    B -- Sim --> D{Início é menor ou igual ao fim?}
    D -- Não --> E[Sistema solicita correção do intervalo]
    E --> A
    D -- Sim --> F[Sistema obtém o valor inicial de cada sinal]
    F --> G[Sistema filtra mudanças dentro do intervalo]
    G --> H[Sistema ordena eventos por instante]
    H --> I[Sistema renderiza a visualização temporal]
    I --> J[Usuário navega entre instantes ou ciclos]
```

---

## UC06 - Excluir Sessão

**Ator:** Usuário

**Pré-condição:** deve existir uma sessão ativa.

**Descrição:** Remove os arquivos enviados e todos os artefatos gerados para o projeto.

```mermaid
flowchart TD
    A[Usuário solicita a exclusão] --> B[Sistema valida o project_id]
    B --> C{Sessão pertence à área permitida?}
    C -- Não --> D[Sistema rejeita a operação]
    C -- Sim --> E[Sistema remove a pasta raiz da sessão]
    E --> F[Sistema limpa o estado do frontend]
    F --> G[Sistema retorna ao estado inicial]
```

---

# Rastreabilidade entre Requisitos e Casos de Uso

| Requisito funcional | Caso de uso relacionado |
|---|---|
| RF01 - Enviar projeto | UC01 - Enviar Projeto |
| RF02 - Validar projeto | UC01 - Enviar Projeto |
| RF03 - Criar sessão isolada | UC01 - Enviar Projeto |
| RF04 - Mapear hardware | UC02 - Mapear Hardware |
| RF05 - Consultar estrutura mapeada | UC02 - Mapear Hardware |
| RF06 - Simular execução | UC03 - Simular Projeto |
| RF07 - Processar mudanças dos sinais | UC03 - Simular Projeto |
| RF08 - Selecionar sinais | UC04 - Selecionar Sinais |
| RF09 - Definir intervalo de tempo | UC05 - Definir Intervalo e Visualizar Mudanças |
| RF10 - Visualizar mudanças dos sinais | UC05 - Definir Intervalo e Visualizar Mudanças |
| RF11 - Navegar pela simulação | UC05 - Definir Intervalo e Visualizar Mudanças |
| RF12 - Apresentar logs e erros | UC01, UC02 e UC03 |
| RF13 - Excluir sessão | UC06 - Excluir Sessão |

## Cobertura do fluxo principal

| Etapa | Requisito funcional | Caso de uso |
|---|---|---|
| Upload da pasta com arquivos Verilog | RF01, RF02 e RF03 | UC01 - Enviar Projeto |
| Mapeamento do hardware com Yosys | RF04 e RF05 | UC02 - Mapear Hardware |
| Simulação com Icarus Verilog | RF06 e RF07 | UC03 - Simular Projeto |
| Escolha dos sinais | RF08 | UC04 - Selecionar Sinais |
| Escolha do intervalo e inspeção das mudanças | RF09, RF10 e RF11 | UC05 - Definir Intervalo e Visualizar Mudanças |

Todas as etapas do caso de uso principal possuem requisito funcional e caso de uso correspondente.
