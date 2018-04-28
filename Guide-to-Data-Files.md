Some video games, especially more standard platformers and shooters, have their assets arranged into functioning characters and playable levels by human designers. In unity, such games are written mainly using the scene view, with each scene representing an in-game scenario or room.

The cool-tapes-galaxy by contrast relies heavily on computer generation to take basic building blocks and arrange them into more complex elements at run-time. Outside of the opening menu, a few control objects and a camera, the game itself is built on top of a blank scene. There is no information in the game scene that tells it what components are available.

This is made possible by **Data Files**, text files that specify lists of elements and the static resources they should use. These are read in by the game at startup and used to generate in-game elements such as ships, items, creature organs, and even UI elements. 

### Reading and Modifying Data Files
Since Data Files serve as a transition point between raw assets and scripts, even non-programmers will need to access and modify them.

Datafiles can be found in **Assets/Resources/Text**

While Data Files use a structured description method (XML to be specific) capable of being read by a machine, they contain only data, as opposed to scripts, which contain actual game logic. Essentially, a datafile is a list of items and their attributes.

**XML** uses two basic structures to describe entities: **Nodes** and **Attributes**

Nodes are composed of pairs of opening and closing tags. a tag is composed of an identifier inside **angle brackets**
<br>ex 1.<br>
```
<myNode>

</myNode>
```
