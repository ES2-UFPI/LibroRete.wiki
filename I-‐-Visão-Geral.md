# Visão Geral
![image](https://github.com/user-attachments/assets/6fc46fd5-e45c-4a87-997d-e1aab029e6e8)


O projeto será construído seguindo a arquitetura em camadas, especificamente a arquitetura de 3 camadas: Apresentação, Negócio e Dados.
* A **camada de Apresentação** fornecerá ao usuário interfaces gráficas para que as ações do mesmo sejam capturadas, processadas e enviadas para a camada de negócio. Ex.: A camada de aplicação fornecerá o botão “Cadastrar” que ao clicar, irá gerar um evento que será processado na camada de negócio.
* A **camada de Negócio** será responsável pelas regras que regem o sistema. Ex.: Assim que o usuário requisitar a mudança de senha, um email será mandado a ele verificando a autenticação.
* A **camada de Dados** será onde as informações serão armazenadas e coletadas pela camada de negócio.

Uma camada não pode acessar diretamente outra camada mais profunda sem passar pela camada intermediária. Por exemplo, a camada de apresentação não deve acessar ou manipular dados diretamente no banco, e a camada de dados não deve interagir com a interface do usuário. 
Esse modelo foi escolhido pela capacidade de separar as responsabilidades em camadas distintas, o que facilita a implementação de testes unitários e a adição de novas funcionalidades. Dessa forma, as alterações ou adições em uma camada podem ser realizadas sem comprometer o funcionamento das demais, promovendo maior modularidade e estabilidade no sistema.

_Exemplo de Utilização_: Imagine que um cliente deseja realizar um novo cadastro. A camada de apresentação fornece uma interface com o botão "Cadastrar", que, ao ser clicado, gera um evento para reunir as informações do cliente e enviá-las para a camada de negócio. Na camada de negócio, são aplicadas as regras necessárias para a criação do novo usuário, como a verificação de existência do e-mail no sistema. Para isso, a camada de negócio faz uma requisição à camada de dados, que responde se já existe um usuário com aquele e-mail. Com essa resposta, a camada de apresentação exibe ao cliente se o cadastro foi realizado com sucesso ou não.
