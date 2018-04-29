Before you make animations for the project, you obviously need unity and the project. If you don't have them:<br>
get unity free <a href="https://unity3d.com/">here</a><br>
get the project by following <a href="https://github.com/SkulkingScavenger/the-cool-tapes-galaxy/wiki/Getting-and-Uploading-the-Project-Using-Git">This Guide</a>

The first thing you need to do is run unity and open the project. Not strictly of course, you could put your images in the folder without running unity, but just do it this way.

Images go in `Assets/Resources/Sprites` or an appropriate sub-directory thereof. (Just do this in your file explorer)

Now to actually do stuff, you need to adjust some settings in the editor. If you're making an animation, your .png file should contain all the frames you want to animate. You are encouraged to pack all animations of a single object into a single sprites sheet made up of **cells of uniform size**, each of whose width and height are both **powers of 2**

Open the **Project Viewer** in Unity (usually starts at the bottom of the editor) which is basically a souped up file explorer. Find your Sprite (the image you loaded). Click the image and its settings should appear in the **Inspector Window**

<img src="https://skulkingscavenger.github.io/the-cool-tapes-galaxy/content/sprite_inspector_guide.png" alt="Figure 1">

By default your Sprite will have a type of `single sprite`. Click the dropdown and change this to `multiple`. This will unlock the **Edit Sprite Button**. Click it to open the **Sprite Editor** window.

<img src="https://skulkingscavenger.github.io/the-cool-tapes-galaxy/content/sprite_editor_guide.png" alt="Figure 1">

The Sprite Editor can do lots of things but if you did like I said and made a uniform grid you can use the **slice** tool at the top of the window to automatically break the spritesheet into its component cells.

Now if you exit the editor, you will notice a tiny arrow on your sprite object in the project viewer. Click this to expand the frames. 

### This is Where it Gets Weird

Click the frames to select them. Hold shift and/or control (no idea what to do on OS besides windows) to select multiple frames, then **drag and drop them onto the scene**.

Unity will prompt you to save the animation. Do so in `Assets/Resources/Animations/Clips`. Go to the "Naming Conventions" Section of this article to make sure you name it right.

This will do three things 
* create an **GameObject** with **Sprite Renderer** and **Animator** components in the scene (leave this for now but delete it before saving the scene)
* Create the **AnimationClip** wherever you saved it
* Create an **AnimationController** in the same folder

Move the controller into the `Assets/Resources/Animations/Controllers` folder, just to be clean.

Now, click on the new GameObject in the scene. Then, in the very top bar, click `Windows > Animation` ("animation", **NOT** "animator" they're both there and related to animation, but animation is the one we want right now). You should see the **Animation Window** appear. click the arrow next to "Sprite" and you should see the frames lined up.

Whenever you add an animation, please stretch it out to last 1:00. do this by dragging the mouse over the little gray diamonds at the top of the **frames box**. they should turn blue and some blue handle bars should appear. drag these out so the last one is under 1:00

Thats it. you made your first animation. To add new animations to the controller, click the name of the animation in the animation window (next to some scroll arrows). a popup will come out with a "create new clip" thing. click that. It will make a new empty clip. drag frames from the sprite to make an animation. keep doing that till you're happy.

Lastly, remember to delete the dummy object that was accidentally created. Then save project, save scene, and push it to github.

# Naming Conventions
Right now we only have naming conventions for organs, but that's probably what you're making animations for anyway.

organs go "<organname>_<directionletter>_<animationname>" 
so for instance an animation called "idle2" for an organ named "Large Jointed Arm" meant to be on the Right would be:<br>
`large_jointed_arm_r_idle2`

all file names ever should be lowercase only

<a href="https://github.com/SkulkingScavenger/the-cool-tapes-galaxy/wiki/Guides">Back to Guides Home</a>