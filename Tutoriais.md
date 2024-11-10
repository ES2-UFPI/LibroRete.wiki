Tutoriais das tecnologias utilizadas no projeto LibroRete.

# Docker

# Django

# MySql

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

```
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