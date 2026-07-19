# 📟 Pokédex

Uma Pokédex interativa desenvolvida com **HTML, CSS e JavaScript**, consumindo dados da **PokéAPI** para exibir informações de Pokémon em tempo real.

Este projeto foi criado com base no tutorial do canal **Manual do Dev** no YouTube e posteriormente adaptado com algumas modificações e personalizações próprias.

## ✨ Funcionalidades

-   Buscar Pokémon pelo **nome**.
    
-   Buscar Pokémon pelo **número da Pokédex**.
    
-   Navegação entre Pokémon utilizando os botões **Previous** e **Next**.
    
-   Consumo de API utilizando **JavaScript Assíncrono (Async/Await)**.
    
-   Interface inspirada em uma Pokédex clássica.
    
-   Exibição de sprites animados da quinta geração.
    
-   Tratamento de erros para Pokémon inexistentes.
    
-   Implementação personalizada do **MissingNo**, exibido quando um Pokémon não é encontrado.
    

## 🛠️ Tecnologias Utilizadas

-   HTML5
    
-   CSS3
    
-   JavaScript (ES6+)
    
-   PokéAPI
    

## 📂 Estrutura do Projeto

```text
├── css/
│   └── style.css
├── js/
│   └── script.js
├── images/
│   ├── pokedex.png
│   └── missigno.gif
├── favicons/
└── index.html

```

## 🚀 Como Executar

1.  Clone este repositório:
    

```bash
git clone https://github.com/Joao-Martins-dev/Pokedex.git

```

2.  Abra a pasta do projeto.
    
3.  Execute o arquivo:
    

```text
index.html

```

ou utilize a extensão **Live Server** no VS Code.

## 🔍 Como Funciona

Ao pesquisar um Pokémon, a aplicação realiza uma requisição para a PokéAPI:

```javascript
https://pokeapi.co/api/v2/pokemon/{pokemon}

```

Os dados retornados são utilizados para exibir:

-   Nome
    
-   Número da Pokédex
    
-   Sprite animado
    

Caso o Pokémon pesquisado não exista, a aplicação exibe uma versão personalizada do **MissingNo**, uma modificação adicionada ao projeto original.

## 🎮 Melhorias Implementadas

Além do projeto apresentado no tutorial, foram realizadas algumas alterações:

-   Adição da imagem personalizada do MissingNo.
    
-   Exibição do MissingNo quando a busca retorna erro.
    
-   Pequenos ajustes de comportamento da interface.
    

## 🙏 Créditos

Este projeto foi desenvolvido para fins de estudo com base no excelente tutorial do canal **Manual do Dev**.

Canal do YouTube:  
[https://www.youtube.com/@ManualdoDev](https://www.youtube.com/@ManualdoDev)

Projeto original utilizado como referência:  
[https://github.com/manualdodev/pokedex](https://github.com/manualdodev/pokedex)

Todas as modificações adicionais presentes neste repositório foram implementadas por João Vitor Albuquerque Martins como prática de aprendizado em desenvolvimento Front-End.

## 📄 Licença

Este projeto possui finalidade educacional e de aprendizado.  
Todos os créditos do conceito original pertencem ao canal Manual do Dev.