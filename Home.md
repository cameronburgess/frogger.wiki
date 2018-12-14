Welcome to the frogger wiki!

# **Project Description:**

The project that I created is a re-make of the retro video game known as Frogger. While there are small differences between this game and the original Frogger, the overall game mechanics are very similar. The game features a player controlled frog that is trying to cross multiple lanes of moving traffic to reach the other side. The frog can move in any of the cardinal directions (up, down, left, or right). If the frog comes into contact with any of the cars or the border of the game-area, the game is lost. However, if the frog makes it all the way across to the end zone, or “pond," the game is won. 

# **Design Description:**

The design of my Frogger game is split into several sections, each with their own module so that each could be developed and tested individually. These modules have been commented on (in the .v files as well as here) in order to offer a description of what each of the modules do.
## _frogger.v_
The top function, which is named frogger, is essentially the function that brings together all of the other functions that generate the core mechanics of the game. The secondary contribution of the top function is to determine the colors of the objects displayed, as well as which objects are displayed. There are two levels in the game, and each has their own distinct set of objects, so a level-selection signal is used to switch between the corresponding sets of objects. Additionally, the top function coordinates the display of the win screen and the game over screen when the proper signals are received from the collision module (detailed later). Lastly, the right-most switch of the DE2-115 board (SW0) is the reset, which is active high, and the switch to the left of it (SW1) is the level select switch (low is level 1, high is level 2).
The final use of the top function is to generate the game’s border, end zone, and the traffic lines that denote the fifteen lanes of traffic. Since these objects are relatively simple and don’t move or change unless the game is won or lost, they are generated in the top function instead of in their own function.
## _clock_converter.v_
The first of the modules instantiated in the top function is clock_converter which converts the board’s clock (which is 50MHz) into a clock that can be used by the vga (which is 25MHz, and called “clk”), and into a clock that is used in the animation of the moving objects (called “update”). This “update” clock effectively controls the speed at which the animated objects are animated. It is much slower than the board clock so that the animation is visually smooth. The update clock is essentially a counter that is propagated to multiple places throughout the entire project so that all of the animations update on the same counter. This idea was inspired by a module (called Clks_Generator) from a project found on GitHub, named “snake” (link below). The speed of the update clock was also increased from the original so that the animations were smoother.
## _VGA_Controller.v_
Next is the vga control module, VGA_Controller. This module is responsible for generating and sending out all the signals that are needed for the vga to function properly. In this module, the area of pixels displayed (ScreenArea) is determined, as well as counters that proceed through all the pixels displayed on the screen (xCount and yCount). Additionally, the horizontal and vertical sync signals are created. This module was also borrowed from the “snake” project (link below), and was only edited slightly from the original (names of some elements were changed so that I could better understand what these elements did, and so the names were more concise).
## _player_frog.v_
Another of the modules instantiated in the top function is the player_frog module, which is responsible for generating and animating the movements of the player-controlled “frog.” This module takes in the input signals for the control of the frog, and via a finite state machine, updates the frog’s position at the rate of the “update” clock. In the current design, the frog is able to move in any of the cardinal directions (as mentioned above), and moves as long as one of the control buttons is held down. If a directional input is triggered while a different one is held down, the original direction will be maintained until it is realsed. This enables the player to “buffer” a direction in order to quickly change direction (which can be beneficial to the “survival” of the player during game play). While diagonal movement could have been implemented, it was not, since the original frogger arcade game did not incorporate diagonal motion.
## _lv1car_generator.v and lv2car_generator_
The next two modules are responsible for generating the traffic patterns in the two levels of the game, with lv1car_generator being responsible for the level 1 cars, and lv2car_generator being responsible for the cars in level 2. The two differ in the layout of the levels, but were designed in the same style. There are 15 lanes of traffic, with 115 independent “cars” in level 2 and 81 cars in level 1. Level 2 was designed first, and level 1 is essentially a scaled down (easier) version of level 2. All of the cars in level 1 are the same size (squares), while the level 2 cars are a variety of sizes (namely squares and rectangles). The other major design difference between the two levels is that in level 1 there are three empty lanes, or safe zones, while level 2 has moving traffic in every lane.
The car generation modules are responsible for generating the speed and direction of the traffic. All the cars in the same lane move at the same speed, and if adjacent lanes move in the same direction, they do not have the same speed. Due to the vga display having front and back “porches” the cars need to be recycled back to the start of the lane. This is addressed on a lane by lane basis, so that the spacing between cars in the same lane is consistent.
## _text.v_
This is the text module, which is responsible for the generation of all the written words that appear on the display. When the game is lost, the text “GAME OVER” are displayed in black against a red screen. When the game is won, the text “WIN!” is displayed in a similar style to the game over text, but on a green screen instead of red. In the first level, the words “SAFE ZONE” are written in white on the left side of the empty lanes, and in the top left of the screen is the word “LEVEL” followed by either a “1” or “2” corresponding to the current level selected. All the words were designed in a pixel-block style font, and are scaled to appropriate sizes according to where they are displayed (“SAFEZONE” and “LEVEL 1/2" are smaller than “GAME OVER” and “WIN!”).
## _collision.v_
Last is the function that generates the win and loss conditions. The collision module determines when the frog collides with another object and decides what the outcome of that collision is. The collision module takes in the outputs from the car generators, the output from the frog generator, and the border and end zone from the top function. If the frog collides with either a car or the border, the game over condition is activated. If the frog collides with the end zone, the win condition is turned on. Lastly, if the frog is not colliding with another object, the game condition is set to “alive” and the game continues until a collision is detected. The win and loss states loop into themselves until the reset signal is activated, and the alive state loops into itself until a win or loss condition is triggered.

# **Potential Improvements:**

The two things that could be improved would be the movement style of the frog and the overall aesthetics of the game.
## Movement Style
The current movement style of the frog is not the same as the movement style of the original game of Frogger. In my design, the frog moves continuously while the directional input is pushed, while the original arcade Frogger featured a frog that jumped a fixed distance (the width of one lane). While this might seem like a simple change in the current design on the surface, it should be noted that the level designs were based on a frog that could move continuously. If the frog’s movements were adjusted to “hops” then the levels may not be winnable.
## Aesthetics 
In terms of overall aesthetics, the current design is rather simple. All of the moving objects are either squares or rectangles, so the “frog” is actually just a green square and the “cars” are simply colored squares and rectangles. The frog sprite could be designed to actually resemble a frog, and the cars could be designed to look like actual vehicles. In my project the objects were not more detailed, as the addition of these visual details would not introduce any additional logic, they would only make the assignments that generate the objects longer/more complicated.

# **Conclusion:**

In conclusion, this project created a game that is similar to the classic arcade game of Frogger. The player controls a “frog” and attempts to cross multiple lanes of traffic without colliding with the border of the screen or any of the “cars” moving across the lanes. If the player collides with a car or the border, the game is lost; however, if the player successfully reaches the end zone, or “pond,” then the game is won. There are two different levels that the player can choose from, with level 2 being more difficult than level 1. While the project and modules are thoroughly commented, this document gives a wider description about what each module does and how it does it.

# **Works Cited:**

The modules “_VGA_Controller_” and “_clock_converter_” (originally named “_Clks_Generator_”) were borrowed from a project on GitHub called **snake-game-FPGA-Verilog** (https://github.com/mohamedAlmorsi/snake-game-FPGA-Verilog). This project enabled me to display objects on the vga monitor, and inspired me to create individual .v files for my different modules (which let me test them independently without messing with the functionality of my top function).

# **Pictures of Project Features**
## Game Over Screen

![](https://github.com/cameronburgess/frogger/blob/master/game_over_screenshot.jpg)

## Victory Screen

![](https://github.com/cameronburgess/frogger/blob/master/win_screenshot.jpg)

## Level 1 Initial Layout

![](https://github.com/cameronburgess/frogger/blob/master/level_1_screenshot.jpg)

## Level 2 Initial Layout

![](https://github.com/cameronburgess/frogger/blob/master/level_2_screenshot.jpg)