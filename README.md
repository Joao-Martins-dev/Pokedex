#  📟  Pokedex

An interactive Pokédex built with **HTML, CSS, and JavaScript**, using data from the **PokéAPI** to display Pokémon information in real time.

This project was created following a tutorial from the **Manual do Dev** YouTube channel and later customized with additional features and personal modifications.

## ✨ Features

-   Search Pokémon by **name**.
    
-   Search Pokémon by **Pokédex number**.
    
-   Navigate between Pokémon using **Previous** and **Next** buttons.
    
-   API consumption using **Async/Await**.
    
-   Classic Pokédex-inspired interface.
    
-   Display of animated Generation V sprites.
    
-   Error handling for invalid Pokémon searches.
    
-   Custom **MissingNo** implementation when a Pokémon is not found.
    

## 🛠️ Technologies Used

-   HTML5
    
-   CSS3
    
-   JavaScript (ES6+)
    
-   PokéAPI
    

## 📂 Project Structure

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

## 🚀 Getting Started

1.  Clone this repository:
    

```bash
git clone https://github.com/Joao-Martins-dev/Pokedex

```

2.  Open the project folder.
    
3.  Run:
    

```text
index.html

```

or use the **Live Server** extension in VS Code.

## 🔍 How It Works

When a Pokémon is searched, the application sends a request to the PokéAPI:

```javascript
https://pokeapi.co/api/v2/pokemon/{pokemon}

```

The returned data is used to display:

-   Pokémon name
    
-   Pokédex number
    
-   Animated sprite
    

If the Pokémon does not exist, the application displays a custom **MissingNo** screen, which is one of the modifications added to the original tutorial project.

## 🎮 Custom Modifications

Additional changes made beyond the original tutorial include:

-   Custom MissingNo image.
    
-   MissingNo display when a search fails.
    
-   Small interface behavior adjustments.
    

## 🙏 Credits

This project was created for educational purposes based on the excellent tutorial provided by **Manual do Dev**.

YouTube Channel:  
[https://www.youtube.com/@ManualdoDev](https://www.youtube.com/@ManualdoDev)

Original reference project:  
[https://github.com/manualdodev/pokedex](https://github.com/manualdodev/pokedex)

Additional modifications and customizations were implemented by João Vitor Albuquerque Martins as part of his Front-End learning journey.

## 📄 License

This project is intended for educational and learning purposes.

Credits for the original concept and tutorial belong to Manual do Dev.