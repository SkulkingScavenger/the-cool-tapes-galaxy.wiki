So you want to use Unity but have no experience using an IDE (integrated development environment), or just overwhelmed by unity's notoriously dense UI? 

Don't Panic! You're not alone, and I'm here to help step you through the process so you don't have to go through the suffering of figuring it all out yourself or dealing with the useless unity video tutorials. 

First, consider the following diagram (this is using version 2017.3.1f1 and may be subject to change someday)
<img src="https://skulkingscavenger.github.io/the-cool-tapes-galaxy/content/unity_guide.png" alt="Figure 1">

1. by default on the left is the **Hierarchy View** that tells you what all is in the current **Scene**

2. is the **Scene View** by default, though the tabs at the top will let you change that if you wish. don't worry about that just yet.

3. on the right (by default) is the Inspector view. this changes depending on context but you can see in the screenshot that I have selected a **sprite** which is one of the more important things for non-programmers to be familiar with.

4. Finally, the **project view** is on the bottom by default. This will display all items located in the **Assets** folder. by clicking different items you can view them in the inspector

?. Finally, at the top, though messed up by win7 screenshot mechanism, is the **Main Toolbar** that includes various extremely important stuff. 

### Hierarchy and Scene View
If you're not a programmer, odds are you won't be using this much, but you might want to test something out. Maybe you'd like to quickly preview an animation or a sprite in-game for instance. 

For basic cases you can just drag and drop items from the project view into the scene and/or hierarchy menus. frequently you may need to do additional setup to actually see what you want to see (the default scene may not be conducive for testing), in which case you can usually delete everything except the camera to get a better view. (DO NOT SAVE SUCH CHANGES, and if you accidentally do, please don't push them, and if you accidentally do please let me know so I can revert them)

### Inspector View
This is a pretty important view, and unfortunately is also fairly complex (since its different for every kind of resource). In fact, its too complex for this brief introduction, but remember what this is for future tutorials.

### Project View
Project view is basically a souped up file explorer. Any changes made here will actually be reflected in the files themselves (ie adding/deleting/moving files will add/delete/move the file on disk and _vice versa_). Changes made in the editor that do not directly modify the base file (such as creating subdivisions in the sprite editor) are stored in .meta files. (I would recommend never directly editing meta files, and in fact, you should hide them to avoid cluttering)

On the left you can see the directory tree for navigating between folders. clicking on the arrows will expand and retract them. clicking on the folders themselves will display their contents in the window to the right. 

The right hand window will show whatever contents happen to be in the folder. standard explorer hotkeys apply (ctrl + click to add/subtract from selection, shift+click to grab multiple items etc.) clicking an individual item will display its details in the inspector.

Right Clicking in this view opens a useful context menu that provides options for viewing, sorting, creating and deleting stuff.

### Main Toolbar
This has a bunch of densely packed stuff. even I don't know what all of it's for. Below are some of the more important ones though.

**File**: In addition to standard save and open file operations, file also contains options allowing you to compile and run the game.

**Edit**: stay away from most of these if you're not a programmer (besides standard copy, paste, undo etc. of course, but you'll use hotkeys for those)

**Assets**: You won't use this as much as you might think. most of this stuff is easier to do using drag & drop and project viewer

**Game Object** and **Component**: 
Don't worry about these if you don't want to edit code.

**Window**<br>
This is an important one so pay attention.
This menu has a bunch of stuff that will be useful in other tutorials. I can't cover them all here but be aware that this exists. Knowing this will save you headaches later.

**Help**<br>
Whatever this does, it's not what it says it does. Well, that's not fair, but the only thing that is actually helpful is the Scripting API, which is a code thing. the other resources are pretty useless imo, 

but then, maybe you'll have better luck.

<a href="https://github.com/SkulkingScavenger/the-cool-tapes-galaxy/wiki/Guides">Back to Guides Home</a>

