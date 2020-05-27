# 📰 Escopo e Metodologias

### ✍🏻 Escopo

   Durante os passos iniciais, startups estão inseridas em um ambiente de total incerteza e todos os esforços são no sentido de encontrar um modelo de negócio. Após a definição do modelo e com o surgimento e crescimento das receitas inicias ,novos investimentos serão necessários para tornar o negócio repetível e escalável a ponto de se tornar uma empresa altamente rentável. Possuímos hoje, apenas uma ideia do que o Dale.gg pode ser tornar no futuro, uma empresa altamente rentável. Para isso se faz necessário um gerenciamento constante do projeto em todos os seus níveis de gerenciamento. 
   
   O cenário do e-sports, vem na ultima década passando por um crescimento exponencial, visto que sempre foi uma modalidade que dava indícios de sucesso provável, por acompanhar as novas tendências comportamentais das gerações que cresceram com acesso à internet. O maior destaque desse mercado, e que aliás é o game mais jogado do mundo, é o League of Legends, que segundo o último levantamento feito pela empresa criadora do jogo (Riot Games) reúne hoje cerca de 100 milhões de jogadores pelo mundo todo. 

   Sendo assim o Dale.gg surgiu como uma opção para os jogadores da região Brasileira poderem conferir tudo o que acontece no seu perfil do League of Legends e nas suas partidas, dando a eles a opção de conferir como estão se saindo em cada um dos seus jogos. Ou seja, o jogador vai poder ver quais são seus pontos fortes e seus pontos fracos, fazendo com que ele possa sempre melhorar no game e chegar a um nível PRO. 

   Além disso o Dale.gg surge com uma opção um tanto quanto inusitada, um módulo chamado "Duozada" onde os jogadores vão poder encontrar seu par perfeito dentro do game, essas pesquisas terão filtros para que os jogadores possam encontrar alguém que possa preencher os seus  pontos fracos, sendo assim, seus indíces de vítoria e etc iriam aumentar exponencialmente dentro do game!

***

### 👨‍🏭 Metodologias

   O projeto se iniciará com a discussão dos requisitos do projeto e da implementação dos diagramas de UML utilizando a ferramenta StarUML, que ajudarão durante todo o processo de planejamento e, posteriormente, no desenvolvimento da aplicação. O desenvolvimento da aplicação começa com uma criação de conta no portal de desenvolvedores do jogo League of Legends, onde poderemos gerar uma chave de acesso a API da Riot Games. 
   
   Com esse acesso, poderemos acessar uma API totalmente RESTful e fazer requisições de variados tipos, a fim de obter os dados dos jogadores. Com este acesso, partirmos para o desenvolvimento de uma API Web Service usando o AdonisJS, onde faremos a requisição a qualquer link da API da Riot Games, tendo um retorno de um arquivo “JSON” com dados encapsulados. A chave para API da Riot Games possui um limite de requisições por segundo e por minuto, onde será necessário a implementação de um banco de dados relacional utilizando o PostgreSQL para não excedermos o limite de requisições.

   Tendo os dados dos jogadores, iniciamos um CRUD de Usuário com autenticação e envio de TOKEN no e-mail para confirmação de cadastro e restauração de senha, sendo assim, já possuímos informações o suficiente para inicialização dos testes unitários com o TDD e testar qualquer funcionalidade futura da aplicação. É seguido um padrão que, após cada funcionalidade implementada via teste unitário seja finalizada, é passado para um segundo tipo de teste utilizando o “Insomnia” para fazer requisições a nossa API Web Service. 

   Digamos que estamos em um ambiente de desenvolvimento e talvez já tenhamos muitas funcionalidades implementadas, nesse caso, utilizamos o padrão Git Flow para desenvolver cada “feature” do nosso projeto e armazenar no repositório do GitHub, além do uso de uma tática de desenvolvimento ágil chamada “Scrum”. Sendo assim, teremos “sprints” de uma semana cada, onde será implementado pelo menos cinco “features” ou mais a cada semana. Ainda na questão GIT, iremos realizar um deploy automatizado da “branch master” na Digital Ocean (VPS), ou seja, a cada “merge” das “pull request” ou “push” na “master”, nossa VPS na Digital Ocean irá se atualizar com os dados recebidos na “branch” do Git Hub. 
   
   Para o módulo “duozada”, iremos precisar ir um pouco mais a fundo nas tecnologias, sendo necessário o uso de “socket.io” para ocorrer o “match” entre usuários e possibilitar também o uso do chat entre os dois, ambos em tempo real. Inicialmente, o objetivo é finalizar uma API Web Service cem por cento RESTful, que irá servir o nosso próximo projeto em React Native. Porém, gostaríamos de implementar, também, algumas simples telas usando ReactJS para demonstrar os retornos da API da Riot Games.

***
# 📊 Diagramas

### 🆔 Diagrama de Classes

<h1 align="center">
    <img alt="DaleggDocs" title="#delicinhas" src="https://user-images.githubusercontent.com/52840235/76259709-f9fab500-6234-11ea-9428-02c1fe1b5a25.png" width="600px" />
    <img alt="DaleggDocs" title="#delicinhas" src="https://user-images.githubusercontent.com/52840235/76259713-fc5d0f00-6234-11ea-94a7-517c54b05547.png" width="600px" />
    <img alt="DaleggDocs" title="#delicinhas" src="https://user-images.githubusercontent.com/52840235/76259721-00892c80-6235-11ea-99b1-721c28b4d233.png" width="600px" />
    <img alt="DaleggDocs" title="#delicinhas" src="https://user-images.githubusercontent.com/52840235/75602169-8670df00-5aa1-11ea-928d-3dd546864504.png" width="600px" />
</h1>

### 🚹 Diagrama de casos de uso

<h1 align="center">
    <img alt="DaleggDocs" title="#delicinhas" src="https://user-images.githubusercontent.com/52840235/75602242-16af2400-5aa2-11ea-8f5b-195c51449db8.png" width="600px" />
    <img alt="DaleggDocs" title="#delicinhas" src="https://user-images.githubusercontent.com/52840235/75602250-29295d80-5aa2-11ea-8ee1-5e61466dee46.png" width="600px" />
    <img alt="DaleggDocs" title="#delicinhas" src="https://user-images.githubusercontent.com/52840235/75602260-3b0b0080-5aa2-11ea-91b9-a485160dfa9c.png" width="600px" />
    <img alt="DaleggDocs" title="#delicinhas" src="https://user-images.githubusercontent.com/52840235/75602268-4a8a4980-5aa2-11ea-8076-18b8957b5292.png" width="600px" />
    <img alt="DaleggDocs" title="#delicinhas" src="https://user-images.githubusercontent.com/52840235/75602272-570ea200-5aa2-11ea-817e-252fed2a20d7.png" width="600px" />
</h1>

### ⏯ Diagrama de sequência

<h1 align="center">
    <img alt="DaleggDocs" title="#delicinhas" src="https://user-images.githubusercontent.com/52840235/76137260-8761bd80-6019-11ea-9266-a25f8cc714a0.png" width="600px" />
    <img alt="DaleggDocs" title="#delicinhas" src="https://user-images.githubusercontent.com/52840235/76137271-a3fdf580-6019-11ea-98c2-e180ac9390a3.png" width="600px" />
    <img alt="DaleggDocs" title="#delicinhas" src="https://user-images.githubusercontent.com/52840235/76137279-ae1ff400-6019-11ea-9eb9-9dd5a3b1bfb9.png" width="600px" />
    <img alt="DaleggDocs" title="#delicinhas" src="https://user-images.githubusercontent.com/52840235/76137286-b841f280-6019-11ea-8e98-94464c4fe120.png" width="600px" />
    <img alt="DaleggDocs" title="#delicinhas" src="https://user-images.githubusercontent.com/52840235/76137288-baa44c80-6019-11ea-8d55-9a75820a1659.png" width="600px" />
</h1>

# 🎲 MER
<h1 align="center">
    <img alt="DaleggDocs" title="#delicinhas" src="https://user-images.githubusercontent.com/52840235/76095315-d6204080-5fa2-11ea-8284-cac61a03cbff.png" width="800px" />
</h1>

***

Feito com 🖤 por [jlenon7](https://github.com/jlenon7) & [Adryell](https://github.com/adryell) :wave: