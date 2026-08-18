# Verilog Simulator

## Apresentação

O Verilog Simulator é uma plataforma web para síntese, mapeamento e simulação de projetos digitais descritos em Verilog e SystemVerilog.

O sistema tem como objetivo facilitar a análise didática de circuitos digitais. O usuário envia uma pasta compactada com os arquivos do projeto, solicita o mapeamento do hardware com o Yosys e executa a simulação com o Icarus Verilog.

Após o processamento, a aplicação permite inspecionar a estrutura sintetizada e acompanhar, ao longo do intervalo de tempo escolhido, as mudanças de valor dos sinais selecionados pelo usuário.

## Escopo do sistema

O sistema permitirá:

* enviar um projeto compactado contendo arquivos Verilog (`.v`) ou SystemVerilog (`.sv`);
* validar e extrair o projeto em uma sessão isolada;
* identificar os arquivos de código e testbench enviados;
* mapear a estrutura do hardware com o Yosys;
* apresentar módulos, componentes, portas e conexões da netlist gerada;
* compilar e simular o projeto com o Icarus Verilog;
* processar o arquivo VCD produzido pela simulação;
* listar os módulos, fios, registradores e demais sinais disponíveis;
* permitir que o usuário selecione os sinais que deseja acompanhar;
* permitir que o usuário defina o instante inicial e o instante final da análise;
* exibir as mudanças de valor dos sinais selecionados ao longo do tempo;
* informar erros de upload, síntese, compilação ou simulação;
* excluir os arquivos temporários associados à sessão.

Cada projeto enviado será processado em uma pasta temporária própria. Essa separação impede que arquivos e resultados de usuários ou execuções diferentes sejam misturados.

## Organização da documentação

A documentação está organizada nas seguintes páginas:

* [[Requisitos e Casos de Uso|Requisitos e Casos de Uso]] - apresenta funcionalidades, regras de negócio, atores e principais interações previstas no sistema.
* [[Modelagem de Dados|Modelagem de Dados]] - apresenta dados de sessão, artefatos gerados, relacionamentos, restrições e decisões de persistência.
* [[Arquitetura do sistema]] - apresenta arquitetura, componentes, fluxo de processamento e tecnologias usadas no projeto.

Tecnologias utilizadas, instruções de instalação e execução, funcionalidades implementadas e demais informações da entrega serão apresentadas no README do repositório.
