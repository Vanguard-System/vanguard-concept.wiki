# Considerações de Segurança

A segurança é uma das prioridades principais no desenvolvimento deste sistema, devido à natureza sensível dos dados envolvidos, como informações financeiras de clientes e motoristas, além de dados pessoais. As medidas de segurança abordadas abaixo visam proteger o sistema contra ataques maliciosos e garantir a integridade dos dados e a confidencialidade dos usuários.

## Autenticação e Autorização
Problema: O sistema deve garantir que apenas usuários autorizados possam acessar suas informações. O uso inadequado da autenticação pode levar a acessos não autorizados a dados sensíveis.

Mitigação:
* JWT (JSON Web Tokens): Para autenticação de sessão, garantindo que cada requisição à API seja feita por um usuário autenticado, validando a identidade com tokens assinados de forma segura.
* OAuth2: Caso haja necessidade de login por terceiros (ex: Google), implementaremos OAuth2 para autenticação externa.
* Autorização baseada em papéis (RBAC): Após o login, cada usuário terá papéis definidos (ex: administrador, motorista, etc.) e permissões específicas para acessar apenas os recursos a que tem direito.

## Proteção Contra Ataques de Injeção (SQL Injection)
Problema: O SQL Injection ocorre quando um atacante consegue manipular consultas SQL, permitindo o acesso ou modificação não autorizada de dados.

Mitigação:
* Uso de ORM (TypeORM): O uso do ORM elimina a necessidade de escrever consultas SQL manualmente, prevenindo ataques de injeção por meio de consultas parametrizadas.
* Validação e Sanitização de Entradas: Todos os dados inseridos pelo usuário, como nome, e-mail e valores numéricos, serão validados e sanitizados utilizando bibliotecas de validação, como class-validator no NestJS.

## Proteção de Dados Sensíveis
Problema: O sistema lida com informações financeiras e dados pessoais, que devem ser protegidos contra vazamentos ou acessos não autorizados.

Mitigação:
* Criptografia: Todos os dados sensíveis em trânsito serão protegidos por HTTPS, e dados sensíveis em repouso serão criptografados.
* Criptografia de Senhas: Usaremos algoritmos de hash seguros, como bcrypt, para garantir que as senhas dos usuários não sejam armazenadas em texto simples.
* Criptografia de Dados Pessoais e Financeiros: Dados financeiros e pessoais (ex: informações de pagamento) também serão criptografados no banco de dados para proteção adicional.

## Monitoramento e Log de Atividades
Problema: A falta de monitoramento e logs de atividades pode dificultar a detecção de comportamentos maliciosos.

Mitigação:
* Log de Eventos Críticos: Atividades importantes, como login de usuários e alterações em dados financeiros, serão registradas de forma segura.
* Ferramentas de Monitoramento: Usaremos ferramentas como Prometheus, Grafana ou Elasticsearch para monitorar a integridade do sistema e identificar padrões suspeitos em tempo real.

## Proteção Contra Ataques de Força Bruta
Problema: Ataques de força bruta tentam adivinhar senhas ou tokens de autenticação.

Mitigação:
* Limitação de Tentativas de Login: Implementaremos uma limitação no número de tentativas de login falhadas. A conta será bloqueada temporariamente após várias tentativas falhadas consecutivas.
* Autenticação Multifatorial (MFA): Implementaremos a MFA, permitindo que o usuário precise de um segundo fator de verificação (como código SMS) para se autenticar.
