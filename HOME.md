![Logo do Senai](https://github.com/Henrique-Botelho/api-cantina/blob/main/assets/github-imgs/capa-senai.png)

Esta Wiki traz a documentação detalhada da API - Cantina, uma parte do Trabalho de Conclusão de Curso da Turma 3DM-A da [Escola SENAI Suíço Brasileira *"Paulo Ernesto Tolle"*](https://suicobrasileira.sp.senai.br/) - 2023. O projeto, como um todo, se resume a um sistema Web capaz de administrar os produtos da cantina, administrar pendências de clientes e fornecer um cardápio online disponível para todos os funcionários, professores e estudantes da escola.

# Resumo
O backend do TCC - Cantina é uma API RESTful inteiramente feita com [Node](https://nodejs.org/en)(versão @18.14.0 ou superior) e o framework [Express](https://expressjs.com/pt-br/), ideal para a criação facilitada de servidores em NodeJS. A API **não** é pública sendo de uso **exclusivo** para a aplicação em React desenvolvida para o acesso dos funcionários ao sistema. Todos os endpoints são privados e a autorização para o acesso a cada recurso é explicada na seção [Autorização]().

# Como usar essa documentação?
Essa documentação é dividida de acordo com o fluxo lógico da API. Assim, a descrição começa desde o arquivo [index.js](), com a importação da bibliotecas necessárias, o controle dos [routers]() e a definição das variáveis de ambiente, até à explicação detalhada das funções que executam ações específicas em cada endpoint. A documentação é dividida em duas partes:
  * Código Fonte - descrição detalhada da estrutura e funcionamento da API;
  * Utilização - explicação de como a aplicação React utiliza cada endpoint.

# Agradecimentos

