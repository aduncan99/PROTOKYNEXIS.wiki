# Basic Usage  
Before you get started with PROTOKYNEXIS, there are a few things you'll need to know.  

### 1. The GameScreen 
> This is the first thing you need when using PROTOKYNEXIS. It is linked to an HTML canvas, which in turn is the 'viewport' of the game.  
> Creating a GameScreen:  
> ```  
> const canvas = document.getElementById('canvas');  
>  
> const gameScreen = new pkEngine.GameScreen(canvas);  
> ```  

### 2. Scenes  
> A GameScreen contains 1 or more Scenes. Each Scene is its own little world, but can still access global variable defined in its parent GameScreen.  
> The easy way to create a Scene:  
> ```  
> const scene1 = gameScreen.createScene('scene name');  
> ```  

