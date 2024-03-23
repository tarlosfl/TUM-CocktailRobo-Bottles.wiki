This page lists the four robo modules used to define subtask within the pour bottle process. Videos show what the task looks like and screenshots detail the .urp file. 
The end details programmatic remarks. 

# 1_home_to_centre.urp

Moves from the home position via one Waypoint to x-mark and grabs the glass placed on the mark. 

https://github.com/tarlosfl/TUM-CocktailRobo-Bottles/assets/46955740/6d727b07-4b87-49dd-9106-ff688755a8f0

# 2_move_bhd_bottles.urp

Moves grabbed glas from x-mark on line behind bottles, specified by Robo-Input-1.

https://github.com/tarlosfl/TUM-CocktailRobo-Bottles/assets/46955740/2454eb62-19d2-4f27-8231-50848431767b

![2_move_bhd_bottles](https://github.com/tarlosfl/TUM-CocktailRobo-Bottles/assets/46955740/0f5c214e-e255-48c2-b6d8-59c198cd28b6)

# 3_pour_bottle_modular_input.urp

Moves from behind bottle position under the bottle and puts down the glass on the table. Then it pours the dispenser Robo-Input-2 times, picks the glass up again, and moves back on line behind the bottle. 

Above procedure will be performed for each bottle specified.
The video shows input [[1,2][0,1]], i.e. pouring bottle 1 twice, and bottle 0 once.

https://github.com/tarlosfl/TUM-CocktailRobo-Bottles/assets/46955740/c880d0a3-d442-48a5-a029-5bc442c451c3

![IMG_2787](https://github.com/tarlosfl/TUM-CocktailRobo-Bottles/assets/46955740/48607a9e-44d0-41fc-aa7f-aca7f40884a3)
![IMG_2788](https://github.com/tarlosfl/TUM-CocktailRobo-Bottles/assets/46955740/7f53e34e-658b-49da-80ee-03666ef14494)
![IMG_2789](https://github.com/tarlosfl/TUM-CocktailRobo-Bottles/assets/46955740/ad7f6c11-f07e-4f47-88d9-438bd638b9a8)

# 4_back_to_x.urp

Moves grabbed glas from line behind bottles to x-mark.


https://github.com/tarlosfl/TUM-CocktailRobo-Bottles/assets/46955740/66f8d055-f2b5-406a-9801-26f9e3401133


![4_move_to_x](https://github.com/tarlosfl/TUM-CocktailRobo-Bottles/assets/46955740/e66b135e-8baa-42eb-b516-f8b6a1d0063a)

# Programmatic Remarks

## Modular Design
Given the specified _ingredients_ parameter, i.e. bottle_number and number_of_shots, the process follows a modular design. This is achieved by using the bottle_number, i.e. Robo-In-1, to specify the x coordinate. 

Specifically, it is used to declare the robo variables _bhd_bottle_ and _undr_bottle_ by subtracting bottle_number-times the distance between the dispenser (0.107m) from the most right (bottle 0) x-coordinate: [0.705 - _In1_*0.107, -0.125, 0.146, ..., ..., ...]

Having these two variables in place, further movements, such as putting down and picking up the glass as well as the dispensing, remain the same except for one edge case described in the following. 

## Edge case 
Bottle number 0 being at the longest distance from the robo center and close to the mounted mixer requires one edge case handling. As the dispensing is not possible in a straight pull, a diagonal pull is performed for this bottle which is handled by if statements in the .urp programm.