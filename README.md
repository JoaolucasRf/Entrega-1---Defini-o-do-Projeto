# Entrega-1---Defini-o-do-Projeto# Entrega 1 – Definição do Projeto

## Participante(s) do Projeto
* João Lucas Rigon Ferreira

## Definição do problema
O projeto visa resolver o problema de gestão de informações e orçamentos em uma oficina mecânica com mais de 30 anos de atuação. Atualmente, o cadastro de clientes, o registro de peças trocadas e o cálculo de valores são feitos inteiramente em blocos de notas de papel. Isso gera um acúmulo excessivo de documentos físicos (ocupando armários inteiros), dificulta a busca pelo histórico de manutenções dos veículos e apresenta um alto risco de perda ou dano das informações. O problema impacta diretamente a organização da oficina, o tempo dos mecânicos/administradores na busca por informações e a segurança dos dados dos clientes.

## Proposta de solução
A solução consiste no desenvolvimento de uma aplicação web responsiva (acessível tanto por computadores quanto por smartphones) que funcionará como uma "versão digital" do bloco de notas da oficina. A interface será desenhada para ser extremamente simples e familiar aos funcionários, permitindo a digitação dos dados do cliente, peças e valores, realizando a soma automática. Ao salvar, os dados serão armazenados em nuvem, garantindo a preservação do histórico e eliminando a necessidade do papel.

### Escopo do MVP (Produto Mínimo Viável)
O escopo mínimo desenvolvido na disciplina contemplará:
1. **Tela de Orçamento ("O Bloco de Notas"):** Um formulário contendo os campos essenciais (Nome do Cliente, Telefone, Placa do Veículo, Descrição do Serviço/Peça e Valor).
2. **Cálculo Automático:** O sistema deverá somar automaticamente os valores das peças/serviços inseridos, exibindo o valor total ao final.
3. **Salvamento e Histórico Básico:** Um botão de "Salvar" que enviará esses dados para um banco de dados simples na nuvem, com uma tela extra listando os orçamentos já criados de forma cronológica.

## Proposta de tecnologia
O projeto utilizará tecnologias web fundamentais, priorizando a acessibilidade e a rápida prototipagem da solução:
* **Frontend (Interface):** HTML5, CSS3 e JavaScript. O desenvolvimento adotará a abordagem *Mobile First*, garantindo que a interface seja responsiva e otimizada para o uso em smartphones durante a rotina da oficina.
* **Backend e Banco de Dados:** Firebase (plataforma do Google). A ferramenta será utilizada como *Backend-as-a-Service* (BaaS) para o gerenciamento do banco de dados e armazenamento em nuvem, garantindo a integridade do histórico de orçamentos e facilitando a recuperação das informações sem a necessidade de manter uma infraestrutura local complexa.

## Cronograma

| Semana | Entregas da disciplina | Atividades Planejadas |
|---|---|---|
| **17/04** | Entrega 1: Definição do projeto | Definição do escopo e das tecnologias. |
| **24/04** | Mentoria | Desenho das telas (Prototipagem no papel ou Figma) e Modelo de Jornada do Usuário. |
| **01/05** | Feriado | Pausa ou início da montagem do ambiente de desenvolvimento HTML/CSS. |
| **08/05** | Mentoria | Desenvolvimento da tela principal (Frontend do "Bloco de Notas" em HTML/CSS). |
| **09/05** | Entrega 2: Documentação parcial | Documentação parcial do projeto. |
| **15/05** | Apresentações do seminário | Apresentação da interface visual pronta e responsiva. |
| **22/05** | Apresentações do seminário | Inclusão do JavaScript para cálculo automático dos valores das peças. |
| **29/05** | Mentoria | Configuração do Firebase e integração inicial do banco de dados. |
| **12/06** | Mentoria | Programação da função de "Salvar" e envio dos dados para a nuvem. |
| **19/06** | Mentoria | Criação da tela de histórico (listar os orçamentos salvos) e testes finais. |
| **26/06** | Entrega 3: Documentação final | Documentação final do projeto. |
| **03/07** | Apresentação final do projeto | Preparação e Apresentação final do projeto funcionando. |
| **10/07** | Apresentação final do projeto | Apresentação final do projeto funcionando. |
| **17/07** | Apresentação final do projeto | Encerramento e Apresentação final do projeto. |
