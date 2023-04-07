Welcome to the GreebliesV1 wiki!

Single Cell Simulation - Greeblies Version 1.0

This program simulates the behavior of a single cell organism. 

<img src="https://github.com/jeanmarin/GreebliesV1/blob/master/images/Green_Greebly.png" data-canonical-src="https://github.com/jeanmarin/GreebliesV1/blob/master/images/Green_Greebly.png" width="100" height="100" />
<br>
* Greens photoplancton organisms are the primary producers of the ecosystem. They don't die of starvation, they have constant light, but they can be eaten by predators. 
<br>
<img src="https://github.com/jeanmarin/GreebliesV1/blob/master/images/Dark_Green_Greebly.png" data-canonical-src="https://github.com/jeanmarin/GreebliesV1/blob/master/images/Dark_Green_Greebly.png" width="100" height="100" />
<br>
* Dark_Greens are the non-reproducing versions of Greens, when two Greens collide they make a new Green and mature to Dark_Green.
<br>
* Both version of photoplancton greeblies can bud more of themselves from light exposure. If they are not kept in check, the simulation will hit bio-critical mass. 
<br>
<img src="https://github.com/jeanmarin/GreebliesV1/blob/master/images/Brown_Greebly.png" data-canonical-src="https://github.com/jeanmarin/GreebliesV1/blob/master/images/Brown_Greebly.png" width="100" height="100" />
<br>
* Browns are the primary consumers of the ecosystem. They eat greens and die of starvation. And are the primary food source for omnivores. 
<br>
<img src="https://github.com/jeanmarin/GreebliesV1/blob/master/images/YellowGreebly.png" data-canonical-src="https://github.com/jeanmarin/GreebliesV1/blob/master/images/YellowGreebly.png" width="100" height="100" />
<br>
* Yellows are the secondary consumers of the ecosystem. They eat greens and browns and die of starvation. And are the primary food source for carnivores.
<br>
<img src="https://github.com/jeanmarin/GreebliesV1/blob/master/images/RED_Greebly.png" data-canonical-src="https://github.com/jeanmarin/GreebliesV1/blob/master/images/RED_Greebly.png" width="100" height="100" />
<br>
* Reds are the tertiary consumers of the ecosystem. They eat yellows and die of starvation.
<br>
<br>
The variables to adjust are the number of organisms, the speed of the organisms, and the light intensity, and starvation counter. The organisms are randomly placed on the screen and move randomly. The organisms are drawn on the screen and the number of organisms of each type is displayed. 
<br>
-- BROKEN -- The organisms are stored in a database. not ready yet. the information is dumped but needs further refinement.
The db updates are working so please make sure you keep an eye on the DB files as they will get big!
Run - import sqlite3.py if you want to dump the contents to the console. 
