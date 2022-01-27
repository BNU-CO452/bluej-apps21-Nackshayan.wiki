# App21-06: Zuul Game - Console Application
*[IntelliJ Ultimate IDEA IJ-App06-Zuul Project](https://github.com/BNU-CO452/BlueJ-Apps)*

## Description (10 Marks)
*The student should write a description of their specific game, including how the game can be won or lost*     

This game is based on the classic console based game  *Colossal Cave Adventure* by Will Crowther (1975) see
  
* [Colossal Cave Adventure Short Play](https://www.youtube.com/watch?v=sfGrPM5Bxeo&ab_channel=FridayNightArcade)     
* [Colossal Cave Adventure Play Through](https://www.youtube.com/watch?v=O3etkSoHrR8&ab_channel=GladeSwope)      
* [Colossal Cave Adventure Clone GitHub Repo](https://www.youtube.com/watch?v=UFu1WGJP6rQ&ab_channel=RedHatDeveloper)  
* [GitHub Repository](https://github.com/tvall43/open-adventure)   
* [Play the Game](https://grack.com/demos/adventure/)

## User Requirements (10 Marks)
*The student should replace the general user requirements below with a full set of specific user requirements of their chosen game* 

You have been tasked with creating a new small version of Zuul to use as proof of concept.  
For this purpose you game should contain a minimum of 8 locations.  
The game prototype must include the following new features:-
1. Add a Player object with status including 2 attributes such as energy level and a score.
2. A set of Items that the player can pick up and use (minimum of 4)
3. A Map object that contains a set of at least 8 interconnected locations
4. An increased set of recognised commands (minimum of 2 additional commands)
5. A clear single objective with a way of winning the game, and losing the game.

Students can work in teams of 2 for this application.

## Zuul Locations (10 Marks)
*The student should replace this simple diagram to show how all the locations in the new game connect*
![Zuul Starting Locations](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/Zuul-00.jpg)

## Software Design (20 Marks)

### UML Use Case Diagram (20 Marks for 10 use cases)
*The student should add a use case diagram summarising the functionality of the game* 

![Use Case Diagram](https://github.com/BNU-CO452/bluej-apps21-Nackshayan/blob/master/app216-zuul/Diagram%202.jpg)  

### UML Class Diagram (20 marks for 10 classes)
*The student should replace this class diagram with a full class diagram of their completed game showing attributes and methods* 

The design must be an extension of this basic design which is based on the [Command Design Pattern](https://refactoring.guru/design-patterns/command).
Using this pattern each **Command** is a kind of **ZuulCommand** (inheritance) and is responsible for executing that command.

![Basic Design](https://github.com/BNU-CO452/bluej-apps21-Nackshayan/blob/master/app216-zuul/Diagram%201.jpg)

*The student should include a more detailed Class Diagram *

## Black Box Testing (20 marks for 20 Black Box Tests)
*Each member of the team must product at least 10 Black Box tests and a minimum of 20 in total*
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|    
| 01 | South from Outside  | "go south" | Enter Lab | Works as expected and energy level decreases by 10 |-|    
| 02 | West from Outside | "go west"|Enter Pub | Works as expected and energy level decreases by 10 |- |    
| 03 | East from Outside | "go east" | "go east" | Works as expected and energy level decreases by 10 |- |
| 04 | North from Outside | "go north" | Enter Field | Works as expected and energy level decreases by 10 |-|
| 05 | Wrong Direction | "go above" | Error message (e.g. "Invalid direction") | Works as expected   |- |
| 06 | No Direction | "go"| Error message: "Go where?" |Works as expected  |- |
| 07 | Blank Input | "-" | Error message: "I don't know what you mean..." | Works as expected |- |
| 08 |Display Commands and Instructions | "help" |Prints command list and the instructions for the game| Works as expected |- |
| 09 |Look Inside Room |"look" |Prints a list of items in the current room | Works as expected |- |
| 10 | Take Item | "take backpack" when outside | Picks up the backpack and stores it in the player's inventory |Works as expected |- |
| 11 | Take Item with No Item Specified | "take"| Error message: "Take what?" | Works as expected |- |
| 12 | Take Invalid Item (doesn't exist) | "take chair" | Error message: "Invalid choice. This item does not exist in this room." | Works as expected | |
| 13 | Drop Item | "drop backpack" with backpack currently in inventory | Drops the backpack in the current room | Works as expected |- |
| 14 |Drop Item with no Item Specified | Drop Item with no Item Specified | Works as expected |-|
| 15 | Drop Invalid Item (not in inventory) | Drop Invalid Item (not in inventory) | Drop Invalid Item (not in inventory) | Works as expected |- |
| 16 | View Inventory with No Items Taken | "items" | Prints a list of items currently in the player's inventory, in this case, it'll have nothing | Works as expected  |- |
| 17 | View Inventory with Item Taken | "items" (after picking up the backpack when outside) | "items" (after picking up the backpack when outside) | Works as expected |- |
| 18 | View Inventory after Dropping Item | "items" (after dropping the backpack) | Prints a list of items currently in the player's inventory, in this case, it'll just have nothing | Works as expected |- |
| 19 | Look Inside Room after Taking Item | "Go Home" from valley | Prints a list of items in the current room, in this case, "NONE" | Works as expected |-|
| 20 | Look Inside Room after Dropping Item | "look" (after dropping the backpack) | Prints a list of items in the current room, in this case, "BACKPACK" | Works as expected |-|
| 21 | Take Consumable Item | "take water" inside the office | Increases player's energy level by 25 | Works as expected |-|
| 22 | Take Valuable Item | "take phone" inside the studio | Increases player's score by 45 |Works as expected  |- |
| 23 | Show Current Status| "status" | "status" | Works as expected | -|
| 24 | Enter Locked Classroom (unsuccessful) | "go west" from the lab with key not in inventory | "go west" from the lab with key not in inventory | Works as expected |- |
| 25 | Enter Locked Classroom (successful) |"go west" from the lab with key in inventory | Print "You use the key to unlock the classroom door." and enter classroom | Works as expected | -|
| 26 | Game Over | Moving between different rooms until player's energy level drops to 0 | Alert the player that they've run out of energy and the game is over, then exit | Works as expected |- |
| 27 | Winning the Game | Pick up all the valuables to reach the score of 200 (the current winning threshold) and before the energy level drops to 0 | Pick up all the valuables to reach the score of 200 (the current winning threshold) and before the energy level drops to 0 | Works as expected |- |
| 28 | Quit Game | "quit" | Prints goodbye message and stops the game | Works as expected |- |

### Blackbox test PDF
[TEST 1](https://github.com/BNU-CO452/bluej-apps21-Nackshayan/blob/master/app216-zuul/Java%20Printing%201.pdf)
[TEST 2](https://github.com/BNU-CO452/bluej-apps21-Nackshayan/blob/master/app216-zuul/Java%20Printing%202.pdf)
[TEST 3](https://github.com/BNU-CO452/bluej-apps21-Nackshayan/blob/master/app216-zuul/Java%20Printing%203.pdf)
[TEST 4](https://github.com/BNU-CO452/bluej-apps21-Nackshayan/blob/master/app216-zuul/Java%20Printing%204.pdf)
[TEST 5](https://github.com/BNU-CO452/bluej-apps21-Nackshayan/blob/master/app216-zuul/Java%20Printing%205.pdf)


* [Tests 01-09](https://github.com/BNU-CO452-JasonH/App06-Zuul/blob/main/App06%20Test%201-9.pdf)
* [Tests 10-20](https://github.com/BNU-CO452-JasonH/App06-Zuul/blob/main/App06%20Test%2010-20.pdf)
* [Tests 21-26](https://github.com/BNU-CO452-JasonH/App06-Zuul/blob/main/App06%20Test%2021-26.pdf)
* [Test 27](https://github.com/BNU-CO452-JasonH/App06-Zuul/blob/main/App06%20Test%2027.pdf)
* [Test 28](https://github.com/BNU-CO452-JasonH/App06-Zuul/blob/main/App06%20Test%2028.pdf)


   
## Game Walkthroughs (Testing 40% of total)

*To test the game the student must produce one example walkthrough of playing the game such as the one shown below, and demonstrate a walkthrough live.
These walkthroughs should include*

1. Going into each of the rooms
2. Winning the game
3. Loosing the game
4. Picking up each item
5. Using each item
6. Using each command word
7. Updating the player status and score
   


## Programming Issues (20 marks for 10 issues)
*Each member of the team must have posted at least 5 issues and a total of 10 issues*

## Application Evaluation (10 Marks for 5 improvements)
*An evaluation with list of at least 5 ways the game can be improved or extended.*