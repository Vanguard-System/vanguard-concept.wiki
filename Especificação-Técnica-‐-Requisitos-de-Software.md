# Requisitos de Software

## Requisitos da Interface do Sistema

Requisitos Funcionais (RF)
* RF01: A interface deve ser responsiva, permitindo o uso em dispositivos móveis e desktops.
* RF02: O design da interface deve ser intuitivo, com fácil navegação para as funcionalidades principais: cadastro de motoristas, controle de viagens, geração de orçamentos, cálculo de salários, etc.
* RF03: O sistema deve fornecer feedback visual claro (mensagens de sucesso, erro e aviso) para cada ação realizada, como o cadastro de motoristas, criação de orçamentos e envio de SMS.
* RF04: O sistema deve exibir um painel de controle inicial após o login, com acesso rápido às principais funcionalidades do usuário (visão geral de orçamentos, viagens, motoristas, etc).
* RF05: O usuário pode personalizar sua interface de acordo com preferências pessoais, como temas e layout (opcional).
* RF06: Todos os formulários de cadastro e edição devem ter validação em tempo real para garantir que os dados inseridos sejam corretos antes do envio.

Requisitos Não Funcionais (RNF)
* RNF01: A interface deve ser otimizada para garantir alto desempenho, com tempo de resposta rápido ao interagir com o sistema.
* RNF02: O design deve seguir padrões de acessibilidade, garantindo que o sistema seja utilizável por pessoas com deficiência.


***


## Requisitos de Login e Autenticação
Requisitos Funcionais (RF)
* RF01: O sistema deve permitir que o usuário faça login utilizando um nome de usuário e senha.
* RF02: O sistema deve suportar recuperação de senha, permitindo que o usuário recupere seu acesso por meio do e-mail.
* RF03: O sistema deve oferecer a opção de lembrar senha para usuários que preferem não precisar digitar a senha novamente.
* RF04: O sistema deve garantir que apenas usuários autenticados possam acessar suas contas e dados específicos.
* RF05: O sistema deve manter sessões de usuário ativas por tempo configurável, com a possibilidade de o usuário se desconectar manualmente.
* RF06: Em caso de tentativas de login falhas consecutivas, o sistema deve aplicar um mecanismo de bloqueio temporário para segurança.

Requisitos Não Funcionais (RNF)
* RNF01: A autenticação deve ser realizada de forma segura, utilizando protocolos como HTTPS e hashing de senhas (ex: bcrypt).
* RNF02: O tempo de autenticação (login e logout) deve ser rápido, não ultrapassando 3 segundos para o processo completo.


***


##  Módulo de Cadastro de Motoristas e Carros
Requisitos Funcionais (RF)
* RF01: O sistema deve permitir o cadastro de motoristas, incluindo nome, CPF, telefone, e-mail, e tipo de pagamento (salário fixo, comissão ou por km rodado).
* RF02: O sistema deve permitir o cadastro de carros, incluindo informações como modelo, placa, capacidade de passageiros, e motorista responsável.
* RF03: O sistema deve permitir edições e exclusões de motoristas e carros com controle de histórico de alterações.
* RF04: O sistema deve associar motoristas a carros para cada viagem agendada.

Requisitos Não Funcionais (RNF)
* RNF01: O sistema deve validar os dados inseridos no cadastro, como CPF e placa do carro, para garantir a integridade das informações.
* RNF02: O tempo de cadastro e edição de motoristas e carros não deve ultrapassar 5 segundos.


***


## Módulo de Criação de Orçamento e Cálculos
Requisitos Funcionais (RF)
* RF01: O sistema deve permitir a criação de orçamentos para viagens, incluindo dados como origem, destino, data, número de passageiros, valor do serviço, tipo de veículo e motorista responsável.
* RF02: O sistema deve calcular automaticamente os custos operacionais (combustível, pedágios, etc.) baseados na distância entre origem e destino e o tipo de veículo escolhido.
* RF03: O sistema deve fornecer uma estimativa de lucro para o orçamento, levando em consideração o custo de operação e o valor cobrado.
* RF04: O sistema deve permitir a geração de PDFs dos orçamentos criados para envio ao cliente.
* RF05: O orçamento deve ser vinculado a uma viagem assim que confirmado.

Requisitos Não Funcionais (RNF)
* RNF01: O cálculo de custos e lucros deve ser realizado em tempo real (menos de 2 segundos por orçamento).
* RNF02: O sistema deve ser capaz de gerar PDFs com boa qualidade gráfica e sem erros de formatação.


***


##  Módulo de Cálculo de Salários dos Motoristas
Requisitos Funcionais (RF)
* RF01: O sistema deve calcular automaticamente o salário dos motoristas com base no tipo de pagamento: fixo, comissão ou por quilômetro rodado.
* RF02: O sistema deve gerar um relatório mensal de salários, com detalhamento por viagem, bônus e deduções (se houver).
* RF03: O sistema deve permitir edições e ajustes no cálculo de salários, caso necessário, como ajustes manuais ou bônus extras.

Requisitos Não Funcionais (RNF)
* RNF01: O cálculo do salário deve ser preciso e atualizado em tempo real, considerando todas as variáveis como distância percorrida e valor da viagem.
* RNF02: O sistema deve gerar relatórios com um tempo de resposta rápido (menos de 3 segundos para cálculos simples)


***


## Módulo de Envio de SMS
Requisitos Funcionais (RF)
* RF01: O sistema deve permitir o envio de SMS para motoristas com as informações das viagens agendadas.
* RF02: O sistema deve integrar com um serviço de SMS, como o Twilio, para garantir a entrega das mensagens.
* RF03: O sistema deve permitir o agendamento de envios de SMS para garantir que os motoristas recebam as informações com antecedência.

Requisitos Não Funcionais (RNF)
* RNF01: O envio de SMS deve ser rápido e confiável, com a entrega da mensagem confirmada dentro de 5 segundos.
* RNF02: O sistema deve garantir que os SMSs enviados sejam seguro e não violem leis de privacidade.


***


## Listagem de Orçamentos Aceitos e Controle de Viagens
Requisitos Funcionais (RF)
* RF01: O sistema deve fornecer uma listagem de orçamentos aceitos, incluindo detalhes como origem, destino, motorista, e custo.
* RF02: A listagem deve permitir filtros e ordenação por data, valor, status (confirmado, pendente) e outros critérios.
* RF03: O sistema deve permitir que os orçamentos aceitos sejam convertidos em viagens confirmadas, vinculando todas as informações necessárias para a execução da viagem.


***


## Banco de Dados
Requisitos Funcionais (RF)
* RF01: O sistema deve utilizar um banco de dados MySQL para armazenar as informações de motoristas, carros, orçamentos, viagens e cálculos financeiros.
* RF02: O banco de dados deve garantir a segurança e integridade dos dados, com backups regulares e suporte a transações.
* RF03: O banco de dados deve suportar consultas rápidas, mesmo com grande volume de dados.

Requisitos Não Funcionais (RNF)
* RNF01: O sistema deve realizar consultas e operações no banco de dados com tempo de resposta inferior a 3 segundos.
* RNF02: O banco de dados deve ser escalável, permitindo aumentar a capacidade à medida que o número de usuários e dados cresce.

