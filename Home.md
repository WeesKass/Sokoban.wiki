# Welcome to the Sokoban wiki!

## Background

   Recently I had an opportunity to get internship in the local company.
We were told to create game for better understanding of the MCV(Model-View-Controller) pattern. 
So here my project comes form. I decided to create Sokoban game stylized as Pacman game.


![pacman](https://i.imgur.com/grnUjqZ.png)

## Project

   Sokoban is a logical puzzle game, in which the player pushes boxes around in a maze according to the plan. 
The goal is to put all the boxes to the given final destination(position).It is a good way to improve logic.

## Feature list:
•	Swing (GUI widget toolkit for Java)
•	Text I/O - level loading from the text file, level format in txt file: 
1 – player (cannot point more than one player)
2 – wall
3 – box (ghost)
4 – position/destination where box has to be placed
•	Exceptions
•	8 Classes 

## Detailed description:
Project done according to MVC pattern. This pattern is used to separate application's concerns.
Project consists of 8 classes:
•	Model - Model represents an object carrying data. It can also have logic to update controller if its data changes.
•	View - View represents the visualization of the data that model contains
•	Controller - Controller acts on both model and view. It controls the data flow into model object and updates the view whenever data changes. It keeps view and model separate.  
•	Main.java is the entry point to the program. The whole project is launched here.
•	4 auxiliary classes: 
1. LevelManager.java - logic for changing levels
2. Audio.java -  runs the second flow, music 
3. Canvas.java - graphics 
4. Parser.java – parses text from files and creates levels

	![project structure](https://i.imgur.com/CaRRROX.png)

	![project structure](https://i.imgur.com/Iwt4p1K.png)

## The way it works:
Viewer class object is created in main method. While creating the object of Viewer class, controller is creating first. 
While creating the object of Controller class model is created and model passes reference to viewer.
In Model the LevelManager and Audio classes’ objects are created. 
After level initialization (checking 1st level validity) music plays around. 
As creation of the model object finishes it returns to Controller, where controller is created, then returns to Viewer and object canvas is created.
Interface with all the working fields and buttons are addressed there: “restart” (shortcut “R”), “next”, “prev”, “turn on/off” the music, “search” buttons.
First three levels are implemented from the bytecode written as 2d array, the rest - from the file. 
After each level completion it adds to the list, where player has option to choose among the completed ones, so player can switch whenever as wishes. 
Also as player completes level it generates to the next one and the sweet music of victory is played. 

![Pacman](https://i.imgur.com/iPvtvuo.png)