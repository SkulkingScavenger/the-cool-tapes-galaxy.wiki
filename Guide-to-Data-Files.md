Some video games, especially more standard platformers and shooters, have their assets arranged into functioning characters and playable levels by human designers. In unity, such games are written mainly using the scene view, with each scene representing an in-game scenario or room.

The cool-tapes-galaxy by contrast relies heavily on computer generation to take basic building blocks and arrange them into more complex elements at run-time. Outside of the opening menu, a few control objects and a camera, the game itself is built on top of a blank scene. There is no information in the game scene that tells it what components are available.

This is made possible by **Data Files**, text files that specify lists of elements and the static resources they should use. These are read in by the game at startup and used to generate in-game elements such as ships, items, creature organs, and even UI elements. 

## Reading and Modifying Data Files
Since Data Files serve as a transition point between raw assets and scripts, even non-programmers will need to access and modify them.

Datafiles can be found in **Assets/Resources/Text**

While Data Files use a structured description method (XML to be specific) capable of being read by a machine, they contain only data, as opposed to scripts, which contain actual game logic, and is much less difficult to read and write. Essentially, a datafile is a list of items and their attributes.

### Syntax
**XML** uses two basic structures to describe entities: **Nodes** and **Attributes**

Nodes are composed of pairs of opening and closing tags. a tag is composed of an identifier inside **angle brackets**, where the opening tag has the identifier immediately after the first `<` and the closing tag has the matching identifier after a `</`.
<br>ex 1.<br>
```
<myNode>

</myNode>
```
Nodes may have other nodes nested inside each other. these child nodes denote that they are sub-objects of their parent. these structures can be as deep as necessary and need not be unique<br>
ex 2.<br>
```
<parent>
  <child>
  </child>
  <differentChild>
  </differentChild>
  <child>
    <grandchild>
    </grandchild>
  </child>
</parent>
```
Attributes are declared inside the opening tag, after the identifier. They consist of (name,value) pairs, separated by colons. values should be given inside quotemarks<br>
ex 3.<br>
```
<characterNode
	name = "Klaus"
	profession = "Wizard"
	level = "17"
>
</characterNode>
```

The cool tapes uses an ever-growing number of specific nodes. I don't have a full list yet. In the meantime, look at existing patterns for guidance. When adding new organs for instance, use the same nodes and attributes in use by existing organs. 

Also, try to keep some modicum of organization (don't put a new type of ship in the "planets.xml" file). some of these files get quite long and it can be hard to find things sometimes.

<a href="https://github.com/SkulkingScavenger/the-cool-tapes-galaxy/wiki/Guides">Back to Guides Home</a>