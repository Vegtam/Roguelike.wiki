The physiology is pretty awesome. I think for that we will need to come up with a model for each body part. Each body part will have to have info on its own status and the stats that it impacts

Then effects will need to be their own objects. We can have permanent effects and temporary ones

Permanent effects will specify what body parts they change and those changes will take effect immediately

Temporary effect will be stored with the character and they will all be checked when actions are taken until they age off

Temporary effects also need to specify what body parts they impact

So poison x could be an effect that impacts sight and hearing till it is cured or ages off

Then there will be another set of objects called actions which will be what the character or other creatures can do. Actions cause effects. Actions have to specify what stats they need to complete the action successfully

Also to set expectations...at the rate we are going it could be 3 months before we get something harvest moon style where we have a character that can move and do basic interaction with the environment. Other people and creatures would be after that

For maps...I recommend you not worry about what can happen at each tile to start ( don't worry about hydration and drainage and such) decide what types of tiles will exist at the region level and then at the local level, make classes for each tile type and then come up with how to randomly make a map of those tile types. After we get that drawing we can add properties to each tile

Seems like land tiles will have their own stats similar in principle to the stats on people or creatures. We will have to figure out later what they are and how they effect the character. Emphasis on later. We will be more motivated the earlier we can see a map and start moving a character around it

to hook into the display each map square should get a tile index..you could use x,y on the tilesheet but a number from 0 to 255 is better. The xy would just get translated to that anyway

We will have to figure out how to get the color too...but that is a more complex process...we need to figure out where the color scheme lives. It might be at the map level rather than the tile level

Like because this is a desert map we use this color scheme and for tundra we use this one

Drawing a map to the screen will be an interesting process...we will have to store the map, and then put creatures on at their current locations.

And actions will change the tiles at map locations for farming and mining and such, while creatures just move over it
I expect there will be a long list of things we do at each turn/time step to redraw everything

Event handling is something that needs doing...I was thinking we would have one set of objects for the model and one for the current view. The controller then takes in events and triggers updates to the model. The view redraws what needs redrawin based on changes it detects in the model. The view will be tied to parts of the model

So we will create a character status view and it will be tied to the character object in the model

The status view will grab what it needs from the model and display

The view may provide a set of event handlers to the controller to restrict commands the user can do in that view

So the map is pretty far away from the display of the map

Allegro events will get translated to game actions based on the key mapping for that view, those actions will define what effect they have on the model

A move right action will not change the map, just the players location on the map

The player will be overlaid at that location during drawing

The dig action would change the map, but it would figure out where by looking at the location of the player and then changing the tile at that location in the map

Ah, that makes sense. Should each tile have bools that denote whether it is diggable, mineable, farmable, and so on?

So as I said before...we can worry about that later. But that could be one way to do it. I think it will be enough of a chore just to generate a none degenerate map of tile indexes?

I am just thinking that we can build the base framework for the MVC first

Then add on climate

Then add on farming, mining etc

We will spend a lot of time building all these features and being able to see them work will be important

So for views I still have a ways to go...the tilemap will be part of a view, but that will have to be attached to model element later...I want to create a way of making text blocks for things like menus and narration. Not sure if we need more than that for elements. then I need a way of positioning arbitrary numbers of each on the screen relative to each other

That's why I keep just making sandbox programs so far. The things I have made so far are just building blocks
You can use tilemap to display a map, but keep them separate because we have more steps to go between game and building blocks

so it generates a flat text of terrainIDs, I'm kind of lost as to where to go from there

Do you have options you are considering?

a reader object that will get the properties of the terrain from the text file?
properties include a displayIndex, which for now is the terrainID
should the reader object be part of an event class though?

so in the actual game...we don't need to use text files to store the maps...the only time we would consider doing that is when we save the game state.

the rest of the time we can store the maps in memory?

so terrain generator generates 1 map tile based on what is around it right?
(or eventually based on that?)

yes

(it is ok for the answer to this to be yes) do you want to use the same terrain generation algorithm for the world and local maps?

no, I don't think that local maps will be as extreme, I want them to be generated based on their position on the world map

like a biome type will only generate a defined set of terrain
biome is area on the world map

for now, all biomes will be plains which allow most types of terrain, until we get our character displayed on a map
