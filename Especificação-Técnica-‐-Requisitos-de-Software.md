# Requisitos de Software

## Requisitos da Interface do Sistema

### Requisitos Funcionais (RF)
* RF01: A interface deve ser responsiva, permitindo o uso em dispositivos móveis e desktops.
* RF02: O design da interface deve ser intuitivo, com fácil navegação para as funcionalidades principais: cadastro de motoristas, controle de viagens, geração de orçamentos, cálculo de salários, etc.
* RF03: O sistema deve fornecer feedback visual claro (mensagens de sucesso, erro e aviso) para cada ação realizada.
* RF04: O sistema deve exibir um painel de controle inicial após o login, com acesso rápido às funcionalidades principais.
* RF05: Todos os formulários devem ter validação em tempo real para garantir dados corretos antes do envio.

### Requisitos Não Funcionais (RNF)
* RNF01: A interface deve ser otimizada para alto desempenho, com tempo de resposta rápido.
* RNF02: O design deve seguir padrões de acessibilidade.

---

## Requisitos de Login e Autenticação

### Requisitos Funcionais (RF)
* RF01: O sistema deve permitir login com nome de usuário e senha.
* RF02: Deve haver funcionalidade de recuperação de senha por e-mail.
* RF03: O sistema deve oferecer a opção de lembrar senha.
* RF04: Apenas usuários autenticados podem acessar suas contas e dados.
* RF05: A sessão de usuário deve ser mantida por tempo configurável, com logout manual.
* RF06: Tentativas falhas de login devem acionar um bloqueio temporário.

### Requisitos Não Funcionais (RNF)
* RNF01: A autenticação deve usar HTTPS e hashing seguro (ex: bcrypt).
* RNF02: O tempo total de login/logout não deve ultrapassar 3 segundos.

---

## Módulo de Cadastro de Motoristas e Carros

### Requisitos Funcionais (RF)
* RF01: Deve permitir o cadastro de motoristas com dados como nome, CPF, telefone, e-mail e tipo de pagamento (fixo, comissão ou por km rodado).
* RF02: Deve permitir o cadastro de veículos, com modelo, placa, capacidade e motorista associado.
* RF03: Motoristas e carros devem poder ser editados e excluídos, com controle de histórico.
* RF04: O sistema deve associar motoristas a carros em viagens agendadas.

### Requisitos Não Funcionais (RNF)
* RNF01: Deve validar CPF e placa do carro.
* RNF02: Operações de cadastro/edição devem ser concluídas em até 5 segundos.

---

## Módulo de Criação de Orçamento e Cálculos

### Requisitos Funcionais (RF)
* RF01: Deve permitir criação de orçamentos com origem, destino, data, cliente, tipo de veículo e motorista.
* RF02: Deve calcular automaticamente os custos operacionais (combustível, pedágios, etc.) com base na distância e tipo de veículo.
* RF03: Deve incluir quilometragem adicional para deslocamento urbano.
  - RF03.1: A quilometragem adicional deve corresponder a 7% do total da distância calculada.
* RF04: Deve calcular o custo do diesel e validar em relação ao valor da viagem.
  - RF04.1: O custo do diesel não deve ultrapassar 30% do valor total da viagem.
* RF05: Caso o custo do diesel ultrapasse uma porcentagem, o valor do km deve ser ajustado automaticamente.
  - RF05.1: A porcentagem a ser calculada deve ser 30% da viagem.
* RF06: Deve permitir reajuste manual dos valores calculados.
* RF07: Deve estimar o lucro com base nos custos operacionais e no valor cobrado.
* RF08: Deve permitir registrar custos imprevistos e associá-los à viagem.
* RF09: Deve gerar PDFs dos orçamentos com todos os dados relevantes:
  - Custos operacionais
  - Impostos aplicáveis
  - Lucro estimado
* RF10: Orçamentos confirmados devem ser automaticamente vinculados a uma viagem.

### Requisitos Não Funcionais (RNF)
* RNF01: Todos os cálculos devem ocorrer em tempo real (menos de 2 segundos).
* RNF02: PDFs devem ser gerados com qualidade gráfica e sem erros de formatação.
* RNF03: Valores de cálculo devem ser obtidos via APIs.
* RNF04: O sistema deve manter logs de alterações manuais em orçamentos e custos.
* RNF05: PDFs devem ser armazenados com:
  - Controle de versão
  - Segurança (criptografia e acesso controlado)

---

## Módulo de Cálculo de Salários dos Motoristas

### Requisitos Funcionais (RF)
* RF01: O sistema deve calcular salários com base no tipo de pagamento:
  - Fixo
  - Comissão
  - Por km rodado
* RF02: O sistema deve aplicar regras específicas ao cálculo:
  - RF02.1: R$ 200 por diária
  - RF02.2: R$ 35 de vale-refeição por dia
  - RF02.3: R$ 50 por limpeza de ônibus
  - RF02.4: R$ 35 por lavagem de capa de banco
* RF03: Deve permitir edições manuais e inserção de bônus ou ajustes.
* RF04: Deve gerar relatórios mensais com detalhamento de cada viagem.
* RF05: Deve gerar PDF do holerite com dados detalhados por viagem.

### Requisitos Não Funcionais (RNF)
* RNF01: Cálculos devem ser em tempo real e precisos.
* RNF02: Geração do relatório não deve exceder 3 segundos.
* RNF03: Os PDFs devem estar prontos para envio e com layout profissional.

---

## Módulo de Envio de SMS

### Requisitos Funcionais (RF)
* RF01: O sistema deve enviar SMS com informações de viagens agendadas para motoristas.
* RF02: Deve integrar com serviços externos como Twilio.
* RF03: Deve permitir agendamento de envios.

### Requisitos Não Funcionais (RNF)
* RNF01: A entrega da mensagem deve ocorrer em até 5 segundos.
* RNF02: O envio deve seguir diretrizes de segurança e privacidade de dados.

---

## Listagem de Orçamentos Aceitos e Controle de Viagens

### Requisitos Funcionais (RF)
* RF01: O sistema deve listar orçamentos aceitos com detalhes da viagem.
* RF02: A listagem deve permitir filtros por data, valor e status.
* RF03: Orçamentos aceitos devem ser convertidos em viagens automaticamente.

---

## Banco de Dados

### Requisitos Funcionais (RF)
* RF01: O sistema deve utilizar MySQL para armazenar dados de motoristas, veículos, orçamentos, viagens e salários.
* RF02: Deve garantir integridade dos dados com suporte a transações e backups regulares.
* RF03: O sistema deve suportar alto volume de consultas simultâneas.

### Requisitos Não Funcionais (RNF)
* RNF01: As operações devem ter tempo de resposta inferior a 3 segundos.
* RNF02: O banco de dados deve ser escalável horizontalmente.
