## Visão Inicial da Arquitetura
A arquitetura do sistema de gerenciamento de viagens foi planejada para ser simples, eficiente e fácil de manter. A estrutura será baseada em três camadas principais, sem a utilização de microserviços, a fim de garantir uma abordagem mais direta e simplificada para o gerenciamento da aplicação:

Frontend (React): A camada de apresentação será construída com React, garantindo uma interface de usuário responsiva e moderna. O React possibilita a criação de componentes reutilizáveis, proporcionando uma experiência dinâmica e fluida para o usuário.

Backend (NestJS): A camada de backend será construída usando NestJS, um framework Node.js baseado em TypeScript. Ele adota o padrão MVC (Model-View-Controller), onde a lógica de negócios será implementada de forma clara e organizada. O NestJS é uma excelente escolha para construir APIs RESTful eficientes e escaláveis, mas, neste caso, será utilizado de forma monolítica, sem a necessidade de microserviços.

Banco de Dados (MySQL): O sistema usará MySQL, um banco de dados relacional robusto e amplamente utilizado, para armazenar todas as informações relevantes, como motoristas, viagens, orçamentos, pagamentos, etc. O MySQL fornecerá uma base de dados sólida para garantir a integridade e consistência das informações.

As interações entre o frontend e o backend serão feitas por meio de APIs RESTful, utilizando Axios para as chamadas HTTP.


***


## Padrões de Arquitetura
A arquitetura do sistema segue os seguintes padrões, adaptados para uma abordagem monolítica:

MVC (Model-View-Controller): Este padrão será utilizado para separar as responsabilidades do sistema:

Model: Representa as entidades de dados, como motoristas, viagens e orçamentos.
View: A camada de frontend, construída com React, que interage com o usuário.
Controller: A camada de backend que gerencia as requisições e controla a lógica de negócios.
A separação de responsabilidades facilita a manutenção e escalabilidade do sistema, mesmo sem a adoção de microserviços.

Arquitetura Monolítica: O sistema será implementado como uma única aplicação monolítica, onde todas as funcionalidades (backend, frontend, banco de dados) estarão integradas em uma única unidade. A escolha por uma arquitetura monolítica visa simplificar o desenvolvimento, especialmente em um projeto com escopo mais restrito, como este.


***


## Modelo C4