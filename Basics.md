# Basic Usage  
Before you get started with PROTOKYNEXIS, there are a few things you'll need to know.  

### 1. The GameScreen Object  
> This is the first thing you need when using PROTOKYNEXIS. It is linked to an HTML canvas, which in turn is the 'viewport' of the game.  
> Creating a GameScreen Object (in JS):  
> ```  
> const canvas = document.getElementById('canvas');  
>  
> const gameScreen = new pkEngine.GameScreen(canvas);  
> ```