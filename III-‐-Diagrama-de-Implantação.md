## Diagrama de Implantação
### Diagrama de implantação do LibroRete:
![Diagrama](https://1drv.ms/i/c/9e04f7fb0bb139a8/EXZ2dpUfelJDudIS8UwqvXkB147FHe21a0tPhSCiGac5Bw?e=WhZPMh)

- Os Usuários interagem com a aplicação através de seus navegadores(cliente).
- As solicitações são enviadas ao Servidor Web, que processa as páginas frontend.
- Essas solicitações vão para o Servidor de aplicação.
- O Servidor de Aplicação executa a lógica de negócios e interage com o Servidor de Banco de Dados para recuperar ou armazenar dados.
- lnterações no cliente, servidor de aplicação ou banco de dados não afetam diretamente as outras camadas citadas.
- Cadastro e Login: O usuário acessa a interface da Camada de Apresentação(Aplicação Web), que aciona a API de Autenticação na Camada de Negócio(Servidor de Aplicação). A validação é feita e, após sucesso, o login é registrado.

- Interação com Conteúdo: Ao fazer uma postagem, a camada de Apresentação envia os dados para o módulo de Gestão de Conteúdo na Camada de Negócio, que valida a entrada e armazena a nova postagem na Camada de Dados(Banco de Dados).

- Notificações e Atualizações: Mudanças de perfil ou interações desencadeiam eventos (via Observer) para atualizar os componentes relevantes (como feed e comunidades) em tempo real, garantindo que a Camada de Apresentação seja atualizada para os usuários.
