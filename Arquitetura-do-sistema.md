# Arquitetura do sistema

O sistema utiliza arquitetura cliente-servidor. O frontend é responsável pela interface e interação com o usuário. O backend disponibiliza uma API REST, valida as requisições, gerencia as sessões e coordena a execução das ferramentas de síntese e simulação.

Yosys e Icarus Verilog são executados em containers dedicados. Os containers compartilham com o backend o diretório dos projetos temporários, permitindo que cada etapa consuma os arquivos de entrada e produza seus artefatos de saída.

## Visão geral

```mermaid
flowchart LR
    U[Usuário] --> F[Frontend React]
    F -->|API REST| B[Backend FastAPI]
    B -->|Docker API| Y[Container Yosys]
    B -->|Docker API| I[Container Icarus Verilog]
    B <--> V[(Volume de projetos)]
    Y <--> V
    I <--> V
    Y --> N[Netlist JSON]
    I --> D[Arquivo VCD]
    B --> J[Timeline JSON]
    N --> B
    D --> B
    J --> F
```

## Padrão arquitetural MVC

O backend segue o padrão **MVC (Model-View-Controller)**, adaptado para uma API REST:

- **Model:** representa schemas de entrada e saída, dados da sessão e formatos dos artefatos processados.
- **View:** corresponde às respostas da API, normalmente em JSON ou como arquivo JSON transmitido ao cliente.
- **Controller:** recebe requisições HTTP, valida parâmetros e delega a execução dos casos de uso aos serviços.

No FastAPI, as rotas funcionam como camada de entrada dos controllers. Os schemas Pydantic validam os dados recebidos e enviados, enquanto os serviços concentram regras de negócio, acesso aos arquivos temporários e orquestração das ferramentas externas.

## Arquitetura modular em camadas

O backend é organizado por responsabilidade. A separação entre API, schemas, serviços e integrações reduz o acoplamento e permite testar cada ferramenta isoladamente.

```text
backend/
├── routes/              # Rotas, endpoints e dependências da API
├── schemas/             # Validação e serialização dos dados
├── services/            # Regras e casos de uso da aplicação
├── integrations/        # Integrações com Yosys, Icarus e Docker
├── tests/               # Testes automatizados
├── config.py            # Configurações da aplicação
└── main.py              # Inicialização da aplicação FastAPI
```

Na estrutura atual, a execução do Yosys e do Icarus Verilog ainda pode estar concentrada no serviço Verilog. A pasta `integrations` representa a separação arquitetural prevista para a evolução do projeto.

## Padrão de pastas do frontend

O frontend utiliza **Feature-Based Architecture**. Arquivos são agrupados pelas funcionalidades do sistema, permitindo que upload, síntese, simulação e visualização evoluam de forma independente.

```text
frontend/
└── src/
    ├── features/
    │   ├── upload/             # Envio e validação do projeto
    │   ├── synthesis/          # Mapeamento e visualização da netlist
    │   ├── simulation/         # Execução e estado da simulação
    │   └── signal-viewer/      # Seleção e visualização temporal de sinais
    ├── components/             # Componentes compartilhados
    ├── context/                # Estado da sessão no cliente
    ├── services/               # Comunicação com a API
    ├── types/                  # Tipos compartilhados
    ├── App.tsx
    └── main.tsx
```

Na estrutura atual, funcionalidades visuais podem estar agrupadas em `components`. A organização acima representa o padrão previsto conforme novos recursos forem adicionados.

## Fluxo de processamento

```mermaid
sequenceDiagram
    actor Usuario
    participant Frontend
    participant Backend
    participant Yosys
    participant Icarus
    participant Volume

    Usuario->>Frontend: Envia projeto ZIP
    Frontend->>Backend: POST upload-projeto-zip
    Backend->>Volume: Valida e extrai arquivos
    Backend-->>Frontend: Retorna project_id
    Frontend->>Backend: Solicita mapeamento
    Backend->>Yosys: Executa síntese do projeto
    Yosys->>Volume: Grava estrutura.json
    Backend-->>Frontend: Retorna netlist
    Frontend->>Backend: Solicita simulação
    Backend->>Icarus: Compila e executa testbench
    Icarus->>Volume: Grava arquivo VCD
    Backend->>Volume: Processa VCD
    Backend-->>Frontend: Retorna sinais e timeline
    Usuario->>Frontend: Seleciona sinais e intervalo
    Frontend-->>Usuario: Exibe mudanças no tempo
```

## Responsabilidades dos componentes

### Frontend

- selecionar e enviar o arquivo ZIP;
- manter o identificador da sessão ativa;
- apresentar o estado de upload, síntese e simulação;
- renderizar a estrutura do hardware;
- listar sinais encontrados na simulação;
- validar o intervalo temporal escolhido;
- filtrar e exibir mudanças dos sinais selecionados;
- apresentar erros retornados pela API.

### Backend

- validar arquivo e caminhos recebidos;
- criar uma pasta isolada para cada sessão;
- impedir Zip Slip, Zip Bomb e acesso fora da área permitida;
- localizar arquivos `.v` e `.sv`;
- executar comandos nos containers por meio da API do Docker;
- processar resultados do Yosys e arquivos VCD;
- devolver dados estruturados ao frontend;
- remover arquivos temporários.

### Yosys

- ler módulos Verilog e SystemVerilog sintetizáveis;
- identificar o módulo de topo;
- elaborar e mapear a estrutura lógica;
- gerar relatório e netlist em JSON.

### Icarus Verilog

- compilar fontes e testbench;
- executar a simulação;
- produzir o arquivo VCD com mudanças dos sinais;
- devolver logs de compilação e execução.

## Persistência e isolamento

O sistema não exige banco de dados para o fluxo principal. Projetos, netlists, relatórios, VCDs e timelines são artefatos temporários armazenados no volume compartilhado.

Cada upload recebe um `project_id` no formato `runs/run_<uuid>`. O backend aceita somente caminhos pertencentes a essa área. Ao encerrar uma sessão, o diretório raiz correspondente pode ser excluído integralmente.

## Stack tecnológica

### Backend

- Python 3.13
- FastAPI
- Uvicorn
- Pydantic
- Docker SDK for Python
- VCDVCD

### Frontend

- React
- TypeScript
- Vite

### Ferramentas de hardware

- Yosys
- Icarus Verilog
- formato VCD para registro temporal dos sinais

### Infraestrutura

- Docker
- Docker Compose
- volumes compartilhados
