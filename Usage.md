Below you find where and what to call to pour liquids from the bottle dispenser. 

# CPEE Model
CPEE model **_pour_bottles.xml_** in process hub folder for [TUM-Prak-23-WS](https://cpee.org/hub/?stage=development&dir=Teaching.dir/Prak.dir/TUM-Prak-23-WS.dir/). 

**Variables**: 2d-array input _ingredients_ 

Each inner list [bottle_number, number_of_shots] represents a pair of values:
- bottle_number: The number assigned to the bottle from which shots are dispensed (0-4). Number right to left from front-view (see labels below)
- number_of_shots: The quantity of shots dispensed from the corresponding bottle (positiv integer).
![labeled bottles](https://github.com/tarlosfl/TUM-CocktailRobo-Bottles/assets/46955740/378d287f-d12f-4095-a366-dc4ca9cc1462)


![labeled bottles](https://github.com/tarlosfl/TUM-CocktailRobo-Bottles/assets/46955740/8792a55a-5e9f-457d-a1bf-6292ccdbe581)

**Example**: _ingredients_ = [ [1,2], [0,1] ]

- Two shots from bottle number 1
- One shot from bottle number 0

*Starting & end position* = grabbed glas at x-mark 

