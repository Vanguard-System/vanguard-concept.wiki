# Tema do Projeto
O projeto visa o desenvolvimento de um sistema de gerenciamento de viagens para empresas de turismo. O objetivo principal é fornecer uma plataforma centralizada para o gerenciamento eficiente de motoristas, viagens, orçamentos e salários. O sistema será composto por módulos que permitem:

Cadastro de motoristas e viagens: Acompanhamento de informações detalhadas sobre motoristas e viagens realizadas ou agendadas.
Controle financeiro: Gestão de receitas e despesas associadas às viagens, com a inclusão de custos operacionais como combustível e pedágios.
Orçamentos: Geração automática de orçamentos para viagens, com a possibilidade de criar propostas para os clientes.
Cálculo de salários: Sistema para calcular o salário dos motoristas de acordo com diferentes formas de pagamento (fixo, comissão ou por quilômetro rodado).
Notificações via SMS: Envio de informações sobre viagens confirmadas para os motoristas.
Esse sistema tem como objetivo reduzir erros operacionais, melhorar o controle financeiro e otimizar o processo de comunicação e gerenciamento de recursos dentro das empresas de turismo. A aplicação será construída utilizando as tecnologias React (para o frontend), NestJS (para o backend) e MySQL (para o banco de dados), e contará com a integração do serviço de envio de SMS via Twilio.



***



# Problemas a Resolver
O sistema de gerenciamento de viagens visa solucionar uma série de problemas comuns enfrentados pelas empresas de turismo no processo de gestão de viagens e motoristas. Os principais problemas que serão resolvidos incluem:

Falta de organização no controle de viagens e motoristas: Empresas de turismo frequentemente lidam com um volume grande de dados de forma manual, o que pode gerar falhas de organização e perder oportunidades de otimização.

Dificuldade em calcular receitas e despesas: O controle manual de custos, como combustível, pedágios e outros gastos, é propenso a erros, dificultando a precisão nas finanças da empresa.

Ausência de um sistema de orçamentos eficiente: Muitas empresas ainda geram orçamentos manualmente, o que é demorado e vulnerável a erros. O sistema irá automatizar o processo de geração de orçamentos para viagens, garantindo maior rapidez e precisão.

Gestão ineficaz dos salários dos motoristas: A forma como os motoristas são pagos, seja por salário fixo, comissão ou quilômetro rodado, pode ser difícil de gerenciar sem um sistema específico. O projeto resolverá isso com cálculos automáticos de salários baseados nos diferentes métodos de pagamento.

Comunicação ineficiente com motoristas: A comunicação com os motoristas, muitas vezes feita de maneira informal ou por meios ineficazes, pode levar a falhas na logística. O envio de notificações via SMS permitirá um contato mais direto e eficiente.



***


# Limitações
Embora o sistema de gerenciamento de viagens tenha um escopo abrangente, ele também possui algumas limitações que delimitam seu alcance para este projeto específico. As principais limitações são:

Não incluirá o gerenciamento de reservas de passagens: O sistema não irá lidar com a reserva de passagens para os passageiros, que continuará sendo feito por outros meios ou sistemas.

Foco no gerenciamento interno: O sistema não vai abordar a gestão do histórico de clientes ou a interação direta com eles, o foco será no gerenciamento de motoristas, viagens e finanças internas da empresa.

Não será integrado a sistemas de rastreamento em tempo real dos veículos: Embora o sistema controle viagens e motoristas, não haverá integração com sistemas de rastreamento de localização em tempo real dos veículos. Esse recurso poderá ser considerado em uma versão futura.

Não será responsável pela manutenção dos veículos: O sistema não incluirá o controle de manutenção dos veículos ou sua gestão, como a verificação de custos com peças, manutenções preventivas ou emergenciais.

Não terá suporte para múltiplos idiomas ou moedas: A princípio, o sistema será desenvolvido apenas para uma localidade, sem suporte para diferentes idiomas ou moedas, embora isso possa ser uma melhoria futura.

