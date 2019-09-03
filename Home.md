in this project you have:
* csv to Java
* gps to picxel
* server that make pacman game with ghost enemy and Black rectangles.
* An algorithm that plays the game itself, goes to eat fruits and pacamins and does not clash with black rectangles.
the classs are:
![image](https://user-images.githubusercontent.com/37747268/52631410-6470e280-2ec7-11e9-980b-9b629c3608da.png)

Done by the following techniques:
* An algorithm is realized by a Dijkstra graph which finds the fastest path for the player to fruit or Pacman.
* The Pacman player and the ghosts were made by implementing a master class called Pacman because they all have the same functions.
* The game is played by the gui who realizes the classes - JFrame and mouslisener.