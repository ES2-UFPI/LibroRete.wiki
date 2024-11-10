Tutoriais das tecnologias utilizadas no projeto LibroRete.

# Docker


<h2 align="left">LibroRete - Dockerização</h2>

<p align="center">
  <img src="https://miro.medium.com/v2/resize:fit:640/format:webp/0*rmv6pZTW2hfP2XYd.png">
</p>

<p align="center">
  <img src="https://img.shields.io/docker/v/_/node/22.11-alpine3.19?label=Node%20Docker&logo=docker" alt="Node Docker">
  <img src="https://img.shields.io/docker/v/_/mysql/8.0?label=MySQL%208.0&logo=mysql" alt="MySQL 8.0">
  <img src="https://img.shields.io/docker/v/_/python/3.13?label=Python%203.13&logo=python" alt="Python 3.13">
  <img src="https://img.shields.io/badge/Django-5.1.2-green?logo=django" alt="Django 5.1.2">
</p>


<h3>Introdução</h3>
<p>Tutorial para "dockerizar" o projeto <a href="https://github.com/ES2-UFPI/LibroRete">LibroRete</a> que possui as seguintes tecnologias:</p>

* <a href="https://react.dev/">React</a> 
* <a href="https://www.djangoproject.com/">Django</a> 
* <a href="https://www.mysql.com/">Mysql</a> 
  
<h3>Instalação</h3>

Siga os passos abaixo para configurar o ambiente

1. Instale o **Docker** na sua máquina.  
   Você pode seguir as instruções de instalação no [site oficial do Docker](https://www.docker.com/get-started).

2. Faça um <code>git clone</code> deste repositório: ```git clone https://github.com/mancinidsb/librorete.git```


3. Crie um arquivo *.env* na raíz do diretório que possua os seguintes atributos (os valores podem ser configurados):
  
```env 
  MYSQL_ROOT_PASSWORD=xxx
  MYSQL_USER=xxx
  MYSQL_PASSWORD=xx
  DB_HOST=xxx
  DB_USER=xxx
  DB_PASSWORD=xxx
```
4. Com um terminal aberto dentro do diretório, insira o comando: ```docker compose up --build``` <br>
  &nbsp;&nbsp;&nbsp;&nbsp; Este comando irá utilizar os dockfiles para assim, criar os containers.</p>

<h3>Acessar a Aplicação - FrontEnd</h3>

Após a instalação, o container *frontend-1* mostrará a seguinte mensagem:

![image](https://github.com/user-attachments/assets/af6d2cd9-ce23-4a05-b439-515fa581f665)

Isto, significa que a aplicação *frontend* está rodando no <a href="http://localhost:3000">localhost:3000</a>. Para acessa-lá, basta digitar este endereço no seu navegador de internet.


<h3>Acessar a Aplicação - BackEnd</h3>

Após a instalação, o container *backend-1* mostrará a seguinte mensagem:

![image](https://github.com/user-attachments/assets/c3350381-f174-4b2f-a93d-d2cea4321af4)

Isto, significa que a aplicação *backend* está rodando no <a href="http://localhost:8000">localhost:8000</a>. Para acessa-lá, basta digitar este endereço no seu navegador de internet.
Caso isto não ocorra, espere o terminal não mandar mensagens por alguns segundos. Após isso, acesse o <a href="http://localhost:8000">localhost:8000</a> normalmente.

<h3>Rodar a Aplicação sem o processo de "build"</h3>

Caso queira somente rodar aplicação sem fazer o build das imagens, insira o seguinte código num terminal dentro da raíz do diretório (onde se encontra o *docker-compose.yml*): ```docker compose up```<br>
>**⚠️ATENÇÃO**: Faça isso apenas se apliacação já sofreu o processo de build!


<h4>Rodar Apenas um serviço (FrontEnd ou BackEnd )</h4>

Para rodar apenas o frontend, digite: ```docker compose up frontend```<br>
Para rodar apenas o backend, digite: ```docker compose up backend```<br>

>**⚠️ATENÇÃO**: Apesar de parecer que o docker apenas rodará um ou outro, na prática isto não acontece. <br>

O motivo disto é para evitar que um serviço precise de outro e este, esteja desligado. Para sanar esse problema, foi optado as seguintes dependências:<br>
* Ao rodar o frontend, o backend e o banco de dados serão ligados<br>
* Ao rodar o backend, apenas o banco de dados será ligado.<br>

Desse modo, caso o front faça uma requisição ao back, não ocorrerá uma falha de comunicação.





# Django







# MySql

## Introdução
Neste projeto, utilizaremos o MySQL para a persistência de dados. Amplamente adotado em aplicações web, o MySQL será executado em um contêiner Docker, garantindo um ambiente de banco de dados isolado e facilmente configurável. <br>

Este tópico abordará como acessar o contêiner, bem como executar comandos e scripts SQL diretamente dentro dele, facilitando a interação e a administração do banco de dados no ambiente Docker.

Existem algumas maneiras de acessar o banco de dados: pelo CMD (no Windows), pelo Docker Desktop ou pelo MySQL Workbench. <br>
Para qualquer um dos métodos, é **necessário** que o Docker e os containers do projeto estejam ativos.

<h2>Usando CMD(Windows)</h2>

Com o CMD aberto, digite: ```docker exec -it librorete-db-1 /bin/sh```<br>
Esse comando abrirá o terminal vinculado ao container que contém o banco de dados.


![image](https://github.com/user-attachments/assets/6f88ed73-c262-444b-8cdd-3388b875bd55)

Para acessar o Mysql digite: ```mysql -u <usuário> -p```<br>
No espaço ```<usuário>``` digite o usuário criado no arquivo **.env** na variável **MYSQL_USER**<br>
Lembre-se que o usuário padrão é **root**


![image](https://github.com/user-attachments/assets/6c159076-ce21-4666-aa86-16d343baab1f)


Depois de inserir o comando, digite a senha vinculada ao usuário. Esta senha é a mesma do arquivo **.env** na variável: **MYSQL_PASSWORD**<br>

Após isso, a seguinte tela será mostrada:

![image](https://github.com/user-attachments/assets/ca38bbcf-5f48-4119-94a1-9a4e300c388f)

Com isso, é possivel utilizar comandos SQL<br>
Como no exemplo abaixo, é utilizado o comando ```SHOW DATABASES;``` que mostrará as *Databases* que estam inseridas no container.

![image](https://github.com/user-attachments/assets/a7384807-0c0f-4a21-90b5-95f14f91a2a6)




<h2>Usando o Docker Desktop</h2>

Abra o Docker Desktop e, com os containers ativos, clique no container **db-1**.

![image](https://github.com/user-attachments/assets/555d4af6-8161-4904-ad50-2a1d1dcd3cee)


Vá para o aba **exec**

![image](https://github.com/user-attachments/assets/551b9aa9-d104-4edb-b389-45a2d4b42b9d)


Digite o comando: ```mysql -u <usuário> -p``` e após digitar a senha vinculada ao usuário, será possível executar comandos SQL<br>
Por exemplo:

![image](https://github.com/user-attachments/assets/a80cb5b6-a5aa-414a-8a0f-ee3951248955)





<h2>Usando o MySQL Workbench</h2>


Primeiramente, baixe e instale o MySQL Workbench pelo seu <a href="https://dev.mysql.com/downloads/workbench/">site oficial</a>.

Com o MySQL Workbench aberto, clique no ícone de "+" para criar uma nova conexão<br>

![image](https://github.com/user-attachments/assets/fbfc6991-f1c3-4b2f-ba84-0ad844276c3d)
 
Insira um nome para a sua conexão e o usuário, e em seguida clique em "ok"

![image](https://github.com/user-attachments/assets/a2cb01fb-f65c-4fb4-ad3a-3748fee22ab2)

Será criada uma nova conexão, clique nela para abri-lá

![image](https://github.com/user-attachments/assets/bcac0c83-acdd-40ec-97f3-e30ec246165f)

Em seguida, digite a senha correspondente ao usuário

![image](https://github.com/user-attachments/assets/c1ff1f43-e5d5-4b0f-a37e-6610df1aeba2)

Após isso, será possivel digitar comandos SQL

![image](https://github.com/user-attachments/assets/df1149d9-00ed-4b8b-87d1-0028b8cb8383)






















# React

## Introdução

### O que é React?

React, ou ReactJS, é uma biblioteca JavaScript amplamente usada para criar interfaces de usuário dinâmicas e interativas, com foco em aplicações de página única (SPAs). Desenvolvida e mantida pelo Facebook, tornou-se bastante popular devido à sua eficiência na renderização, facilidade de reutilização de componentes e o suporte de uma comunidade engajada.

SPA é um padrão cujo carregamento de recursos, como CSS, JavaScript e HTML das páginas ocorre um única vez: na primeira vez em que o usuário acessa a aplicação. Logo, isso faz com que o carregamento das novas páginas seja bem mais rápido.

React segue a abordagem do DOM Virtual (Document Object Model), que otimiza o desempenho de renderização ao minimizar atualizações do DOM. Além disso, é rápido e funciona bem com outras ferramentas e bibliotecas.

### Conceitos Fundamentais

#### Componentes
Componentes é um dos principais conceitos de React. Basicamente, são funções JavaScript que você pode enriquecer com markup (HTML). Eles são partes independentes e reutilizáveis de código e aceitam entradas (chamadas de “props”) e retornam elementos React que descrevem o que deve aparecer na tela.

#### JSX
JSX é uma extensão de sintaxe para JavaScript usada para escrever código HTML com JavaScript. Ele lembra linguagens de marcação, mas vem com todo o poder do JavaScript. Usar JSX não é obrigatório, mas é altamente recomendado para programar em React, pois torna o processo de desenvolvimento mais fácil, já que o código se torna mais simples de escrever e ler.

```javascript
// Using JSX
const element = <h1>Hello World!</h1>;

// Using plain JavaScript
const element = React.createElement('h1', null, 'Hello World!');
```

#### Props e State
Componentes React usam props para se comunicar entre si. Todo componente pai pode passar algumas informações para seus componentes filhos, fornecendo-lhes props. Props podem lembrar atributos HTML, mas você pode passar qualquer valor JavaScript por meio delas, incluindo objetos, arrays e funções.

```
const SayHello = () => {
    return (
     <div>
       <p>Hello React<\p>
     </div>
    )
}

// Using props
const SayHelloWithProps = (props) => {
    return (
     <div>
       <p>Hello {props.name}<\p>
     </div>
    )
}
```

Em aplicações reais, clicar em "próximo" em um carrossel de imagens deve alterar a imagem exibida, clicar em "comprar" deve colocar um produto no carrinho de compras.Assim,  os componentes precisam "lembrar" de certas coisas: o valor atual de entrada, a imagem atual, o carrinho de compras. No React, esse tipo de memória específica do componente é chamado de state (estado).

O Hook `useState` fornece duas coisas:
* Uma variável de estado para reter os dados entre as renderizações.
* Uma função de atualização de estado para modificar a variável e acionar o React para renderizar o componente novamente.

```
import { useState } from 'react';

function MyComponen() {
    const [age, setAge] = useState(20);
    const [name, setName] = useState('Joao');
    // ...
```

#### Hooks
Os Hooks permitem que você use diferentes funcionalidades do React a partir dos seus componentes. Você pode usar os Hooks nativos ou combiná-los para criar os seus próprios.


Para mais informações, [documentação do React](https://legacy.reactjs.org/docs/getting-started.html).


### Preparação de Ambiente

A seguir, será mostrado um guia passo a passo para instalar e configurar um ambiente de desenvolvimento React funcional.

Antes de tudo, há alguns requisitos necessários:
* Node.js and npm: o desenvolvimento React depende significativamente do Node.js e npm (Node Package Manager). Eles podem ser baixados e instalados pelo website oficial [Node.js](https://nodejs.org/).
* Editor de Código: Selecione um editor de código que corresponda às suas preferências. As opções mais populares são Visual Studio Code, Sublime Text e Atom. Você pode baixar o Visual Studio Code [aqui](https://code.visualstudio.com).

Com os requisitos baixados, agora podemos criar nossa aplicação React!

Para isso:
* Vá para a pasta onde você quer criar o projeto.
* Abra o terminal e digite o comando `npx create-react-app <Application_Name>`.
* Entre na pasta recém-criada pelo comando `cd <Application_Name>`.
* Abra o projeto dentro do editor de código `code .`.

Você verá essa estrutura de pastas:

![image](https://github.com/user-attachments/assets/46c39335-4eb3-4451-a14b-663f9de7d3ea)

* node_modules: é o diretório criado pelo npm para rastrear cada pacote que é instalado.
* public: contém os recursos públicos da aplicação, como imagens. Ainda, há um arquivo HTML que contém o id "root". É neste id que a aplicação React será renderizada e vai ser exibida.
* src: contém arquivos do componente React que é o responsável por renderizar a aplicação toda.
* .gitignore: nele ficam os arquivos ignorados na hora de subir no Git.
* package-lock.json: descreve as características da dependências usadas na aplicação.
* package.json: é um repositório central de configurações e ferramentas.
* README.md: arquivo que contém informações necessárias para entender o objetivo do projeto.

<br><br>
Abra o terminal integrado no Visual Studio Code com Crtl+' e digite o comando `npm start` que é usado para executar a aplicação.

Após isso, vai abrir automaticamente uma aplicação na porta 3000. E pronto, seu projeto já está funcionando!

Há arquivos que não serão utilizados na aplicação e podem ser deletados. São eles:
* App.css
* logo.svg
* reportWebVitals.js
* setupTests.js
* App.test.js
* favicon.ico
* logo192.png
* logo512.png
* manifest.json
* robots.txt

<br><br>
### Exemplo