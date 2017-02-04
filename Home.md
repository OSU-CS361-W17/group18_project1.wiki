As a user, I want to use the main function to call all others function to play this battleship game. conversation: Players need to create their own ships, and input coordinates data to fire to target. Confirmation: Then the system will judge whether players hit their opponent. As a user, i want until one of the two play's all ship destroyed,to complete the game.

As a user, I want to create each ship and their different property in this game and fire to ship of enemy. Conversation: Set the ship in the game, find and attack enemy ship. Confirmation: Fire to the ship until each user have no ship on the battlefield

As a player, I want to place ship on my plane as game started, so I can start a game.
Conversation:
	There are 5 ships in different length (5,4,3,2,2) to be placed at beginning of game, the player can determine the position (row and column) and vertical or horizontal on 10x10 plane.
Confirm:
	Check each ship in the “table”, record length. Confirm that there are 5 different length ship in the game.

A good story needs to be INVEST
.I is Independent; Stories are easiest to work with if they are independent. Our project has three stories. They are “fetch new model’, “place a ship “and “fire enemy”. They are independent and non-interference.
N is Negotiable. That means a good story captures the essence. Every time We input a complete model and get a new model after calculation.
V is Valuable, Our story is valuable. Every part of our story should valuable to customers. Action in our story such as “fetch a new model” ”place a ship “and “fire” can display the state of the game as a whole.
E is Estimable. That means it is enough to 	help the customer rank and schedule the story’s implementation.
S is small. Good story tend to be small, smaller stories tend to get estimates that are more accurate. Our story is very simple. There are only some easy actions such as “fetching new model”, “place a ship “and “fire”
T is Testable, A good story is testable. Our story has many test case to ensure it is accurate. For example, every time we “fetch a new model”, it will be generate a new model. We only need to figure out if we get a new model when we test a case. When we “place a ship”, we pass an arbitrary model to the arguments and return a new model. We only need to judge if the parts we modify is right when we test a case.
