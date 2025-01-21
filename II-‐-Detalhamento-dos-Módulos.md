## Camada de Apresentação  

![Apresentação Principal](https://github.com/user-attachments/assets/92191d16-81ec-4d89-9709-d530688a88dd)

Dentre os principais módulos que subdividem a camada de apresentação, pode-se destacar os módulos Usuário, Feed de Postagens e Comunidades.  
  
Primeiramente, o módulo Usuário gerencia todas as funcionalidades e interações específicas dos usuários, sendo responsável por oferecer uma experiência personalizada e segura, permitindo que os usuários criem perfis, gerenciem suas informações e interajam com conteúdo e outros participantes da rede social. Como funcionalidades essenciais inerentes a esse módulo, têm-se o Cadastro e Login, Perfil do Usuário, Seguidores, Bate-papo e Histórico de Atividades.  

* **Cadastro e Login**: permite o registro de novos usuários e o acesso dos usuários cadastrados ao sistema, incluindo a validação de dados e suporte para autenticação segura, como tokens de sessão e recuperação de senha.
* **Perfil**: exibe as informações básicas do usuário, como nome, foto de perfil, biografia, e interesses, compondo uma área onde o usuário pode visualizar suas próprias postagens, resenhas e atividades recentes.
* **Seguidores**: permite ao usuário seguir outros membros para acompanhar suas postagens e atividades no feed, além de visualizar a lista de seguidores e seguidos.
* **Bate-papo**: permite aos usuários iniciar conversas diretas e trocar mensagens em tempo real, com notificações para novas mensagens.
* **Histórico de Atividades**: engloba uma lista das atividades mais recentes do usuário na plataforma, como comentários, curtidas, ou novas postagens, ajudando o usuário a rastrear sua própria interação com o conteúdo e comunidade.  
  
O módulo **Feed de Postagens** centraliza a experiência de interação dos usuários com conteúdos, facilitando a visualização, criação e interação com postagens de outros membros da rede social de livros.  
  
* **Exibição de Feed**: apresenta uma lista de postagens feitas por usuários, incluindo elementos visuais claros e bem organizados para cada postagem, destacando o autor, a data, o conteúdo (como resenhas ou fotos) e as interações.
* **Interações com Postagens**: oferece meios para que o usuário possa curtir ou descurtir uma postagem, comentar e compartilhar, além de incluir uma função para reportar postagens, garantindo que a comunidade permaneça segura e adequada.
* **Criação e Edição de Postagens**: permite ao usuário criar novos conteúdos, como resenhas de livros ou fotos com legendas, sendo que apenas o autor de uma postagem tem permissão para editar ou excluir sua própria publicação, mantendo o controle do conteúdo.
* **Comentários**: possibilita aos usuários adicionar comentários às postagens, incentivando a discussão e feedback.  
  
O módulo **Comunidades** oferece um espaço onde os usuários podem se conectar com outros leitores que compartilham interesses semelhantes. Esse módulo permite que os usuários encontrem, participem e criem comunidades temáticas, possibilitando discussões e interações em um ambiente focado e engajador
  
* **Participação e Gerenciamento**: inclui opções para ingressar ou sair de uma comunidade, assim os usuários podem se juntar a uma comunidade para acompanhar postagens e conversas de interesse.
* **Postagens**: área onde os membros podem fazer postagens relacionadas ao tema da comunidade, permitindo compartilhamento de resenhas, recomendações de livros e tópicos de discussão, incluindo as mesmas interações básicas do feed principal, como curtir, comentar e compartilhar postagens, mas dentro de um contexto comunitário.
* **Discussões**: ferramenta de chat integrada para permitir a troca de mensagens entre membros da comunidade, contendo possibilidades de iniciar e responder a tópicos de conversa, mantendo o foco nas interações entre os participantes sobre temas específicos.
* **Notificações**: possibilita o envio de notificações para membros sobre novas postagens, interações em suas contribuições e atualizações importantes da comunidade. 


## Camada de Negócio
### 1. Principais Módulos

(I). Autenticação e Autorização:
- Funcionalidades: Gerenciar o registro, login, e controle de acesso dos usuários. Pode incluir autenticação via redes sociais como Facebook ou Google para facilitar o processo de login.
- Importância: Garante que apenas usuários autorizados possam acessar certas funcionalidades ou dados, além de proteger as informações pessoais dos usuários.
- Padrão de Projeto: Template Method
  - Como Funciona: Este padrão define os passos básicos para autenticação, permitindo que métodos específicos (como login por senha ou redes sociais) sejam facilmente adicionados.
  - Benefício: Mantém o código organizado e fácil de manter, especialmente com múltiplos métodos de autenticação.
- Classes:
Classe Usuário: Contém informações e dados de usuário(ex., roles ou permissões).

(II). Gerenciamento de Perfis:
- Funcionalidades: Permitir que os usuários criem e editem seus perfis, incluindo biografias, listas de livros lidos, favoritos, e interesses literários.
- Importância: Facilita a personalização da experiência do usuário e a conexão com outros membros da rede com interesses semelhantes.
- Padrão de Projeto: Observer
  - Como Funciona: Este padrão notifica outras partes do sistema quando um usuário atualiza seu perfil. Por exemplo, se um usuário alterar seus interesses de leitura, o sistema de recomendação e as comunidades são atualizados automaticamente.
  - Benefício: Permite que diferentes componentes se comuniquem sem estarem diretamente ligados, tornando o sistema mais flexível.
- Classes:
Classe Perfil: Armazena informações de perfil do usuário, como biografia e interesses.


(III). Gestão de Conteúdo e Interações:
- Funcionalidades: Criar, editar e excluir posts; permitir interações como curtidas, comentários e compartilhamentos; fornecer busca por livros, perfis e comunidades.
- Importância: Mantém a plataforma interativa e relevante, incentivando o engajamento social e a troca de interesses literários entre os usuários.
- Padrão de Projeto: Strategy
  - Como Funciona: Este padrão encapsula algoritmos de interação (como curtir, comentar e avaliar) em classes separadas, permitindo alterná-los dinamicamente em tempo de execução.
  - Benefício: Facilita a extensão e manutenção ao adicionar ou modificar tipos de interações sem alterar o código existente, promovendo reutilização e flexibilidade.
- Implementação: PostLikeStrategy, CommentLikeStrategy, CreateCommentStrategy, ReplyCommentStrategy e FollowProfileStrategy, LivroInfoStrategy e GoogleBooksInfoStrategy.
- Padrão de Projeto: Repository
  - Como Funciona: Este padrão centraliza o acesso aos dados de uma entidade, separando a lógica de persistência da lógica de negócios, usando uma interface para consultar, adicionar, atualizar e remover dados.
  - Benefício: Simplifica a troca de tecnologias de persistência, melhora a testabilidade e organiza melhor o código, mantendo a lógica de dados isolada.
- Implementação: Dentro do arquivo repository.py dentro de backend/app/api
- Padrão de Projeto: Facade
  - Como Funciona: Este padrão fornece uma interface simplificada para um conjunto de funcionalidades complexas do backend, permitindo que o frontend interaja com APIs ou serviços sem lidar com a lógica detalhada.
  - Benefício: Reduz a complexidade do código no frontend, centraliza chamadas ao backend e promove maior desacoplamento entre frontend e backend.

### 2. Comunicação entre Módulos
APIs Internas: A comunicação entre os módulos pode ser feita por APIs REST. Por exemplo, o módulo de Autenticação disponibiliza uma API para verificar logins, que o módulo de Perfis usa ao editar dados do usuário.
Eventos Assíncronos: Para atualizações automáticas entre módulos, podem ser usados eventos internos ou tarefas assíncronas. Por exemplo, o módulo de Notificações pode ouvir eventos de novos seguidores ou comentários no módulo de Conteúdo e, automaticamente, enviar notificações aos usuários.

![image](https://github.com/user-attachments/assets/bd581561-aa44-4805-99f7-0062be216df1)

Diagrama com as principais classes dos módulos do backend e as principais operações.
 
## Camada de Dados
A camada de dados utiliza um banco relacional MySQL para armazenar e gerenciar todas as informações essenciais do sistema, garantindo consistência e integridade nos dados de usuários, postagens e interações.