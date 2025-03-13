## Linguagens de Programação
### Frontend: JavaScript/TypeScript com React
Justificativa para a escolha:

* React é uma das bibliotecas mais populares e robustas para desenvolvimento de interfaces de usuário, com excelente performance, fácil escalabilidade e vasto ecossistema de ferramentas.
* O uso de JavaScript/TypeScript para o desenvolvimento do frontend garante compatibilidade com a maioria dos navegadores e facilidade de integração com outras tecnologias. A escolha de TypeScript oferece benefícios como verificação de tipo estático, o que ajuda a reduzir erros em tempo de execução e melhora a manutenção e refatoração do código.
* React é amplamente utilizado para criar aplicações web de uma única página (SPA), permitindo uma experiência mais fluida para os usuários.
* Ecossistema: Com React, você tem acesso a uma grande quantidade de bibliotecas e recursos (ex.: gerenciamento de estado com Redux, roteamento com React Router, etc.), o que facilita o desenvolvimento e integração de novas funcionalidades.

### Backend: TypeScript com NestJS
Justificativa para a escolha:

* NestJS é um framework de Node.js baseado em TypeScript que segue a arquitetura modular, o que torna o código mais organizado e escalável. Ele oferece suporte a injeção de dependências, middleware, pipes, e interceptadores, que ajudam a manter o código limpo e fácil de gerenciar.
* A escolha do TypeScript para o backend traz os mesmos benefícios mencionados para o frontend, garantindo consistência em todo o stack.
* NestJS é altamente compatível com Microservices, GraphQL, REST APIs, e WebSockets, o que oferece flexibilidade para expandir ou modificar o sistema no futuro.

### Banco de Dados: MySQL
Justificativa para a escolha:

* MySQL é um sistema de gerenciamento de banco de dados relacional (RDBMS) amplamente utilizado, que oferece suporte a transações, integridade referencial e é altamente eficiente em operações de leitura e escrita.
* A escolha do MySQL também é justificada pela sua flexibilidade, escalabilidade e a facilidade com que ele pode ser integrado com o NestJS usando TypeORM, facilitando a comunicação entre o backend e o banco de dados.
* Compatibilidade: A maior parte dos desenvolvedores está familiarizada com MySQL, o que facilita o trabalho em equipe e contribui para a manutenção do projeto.


***


## Frameworks e Bibliotecas
### Frontend (React)
* React Router: Biblioteca para gerenciamento de rotas no frontend, permitindo navegação entre diferentes páginas e seções da aplicação de maneira dinâmica.
* Redux (ou Context API): Biblioteca para gerenciamento de estado global, permitindo que dados como o estado do usuário, dados da viagem e do orçamento sejam compartilhados entre diferentes componentes.
* Axios: Biblioteca para fazer requisições HTTP, permitindo que a aplicação se comunique com o backend para buscar dados (como o preço do combustível) ou enviar informações (como detalhes das viagens).
* Material UI ou Bootstrap: Frameworks de UI para criação de componentes visuais responsivos e modernos, que ajudam a construir uma interface de usuário de forma rápida e consistente.

### Backend (NestJS)
* TypeORM: Framework ORM (Object-Relational Mapping) para trabalhar com bancos de dados relacionais como o MySQL. Ele facilita a comunicação entre a aplicação e o banco de dados, tornando as operações de leitura e escrita mais simples e seguras.
* JWT (JSON Web Tokens): Biblioteca para autenticação e autorização no sistema, permitindo que os usuários (empresas) se autentiquem de forma segura e acessem os dados específicos de sua própria conta.
* Twilio SDK: Biblioteca para enviar notificações por SMS aos motoristas, informando sobre viagens confirmadas.
* class-validator: Biblioteca para validação de dados de entrada, garantindo que os dados enviados para a aplicação (como informações de viagens e motoristas) estejam no formato correto antes de serem processados.
* BcryptJS: Biblioteca para criptografia de senhas dos usuários (empresas e motoristas), garantindo a segurança das credenciais de acesso.


***


## Ferramentas de Desenvolvimento e Gestão de Projeto
### Ferramentas de Desenvolvimento
* Docker: Usado para criar contêineres que encapsulam toda a aplicação e suas dependências, garantindo que o sistema funcione de maneira consistente, independentemente do ambiente (local, desenvolvimento, produção).
* Visual Studio Code: Editor de código popular para desenvolvimento frontend e backend, com ótimos recursos de integração com TypeScript, NestJS, React e MySQL.
* Git: Ferramenta de controle de versão para gerenciar o código-fonte e colaborar de forma eficiente com outros desenvolvedores.
* Insomnia: Ferramenta para testar as APIs RESTful do backend durante o desenvolvimento, garantindo que as rotas e funcionalidades estejam funcionando conforme esperado.

### Ferramentas de Gestão de Projeto
* GitHub: Plataforma para controle de versão do código-fonte, facilitando o trabalho colaborativo, acompanhamento de mudanças e revisão de código.
* GitHub Actions: Ferramenta para automação de fluxo de trabalho, como testes automatizados e deploy contínuo (CI/CD).
* Github Projects: Ferramentas de gestão de tarefas e projetos para organizar e priorizar as atividades a serem realizadas no desenvolvimento do sistema.


***


## Ferramentas de Teste
* Jest: Framework de testes unitários para o backend (NestJS), permitindo que você escreva testes para garantir a qualidade e a robustez do código.
* Cypress: Ferramenta para testes de integração e ponta a ponta (E2E) no frontend, ideal para testar a interação do usuário com a interface da aplicação. 