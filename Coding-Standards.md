The Cool Tapes Galaxy is written in C# using the unity engine. I can't assume skill level, so if you're already a wizard bear with my somewhat verbose explanations.

### Code Conventions
Cool Tapes code follows existing trends from the Unity Scripting API regarding naming. All names are `camelCased`.
```
//variables are camelCased
int myNumber = 0;

//classes are Capitalized
class CustomClass : NetworkBehaviour {

}

//functions are Capitalized
public void MyFunction(){
}

// In defiance of unity's example, fields are camelCased
// As far as the user needs to know, they're variables
public int segmentLength {get {return max - min;} set{max = value + min;}}

//folder and script names are Capitalized
Assets/Resources/Scripts/MyScript.cs

//blocks use inline brackets
if (shouldDoThing) {
  DoThing();
} else {
  Dont();
}

//always use TABs not spaces (don't argue)
//tabs should be set to 2 spaces wide if you have the option

//Do not leave commented out code. We have version control for a reason
//Try to keep code sufficiently readable that comments are not necessary
/*
* if comments are necessary, they should state clearly their reason for being
* and under what circumstances they should be updates or removed.
* Use common sense and correct English
*/

```
### Readability Standards
On private projects or even public projects with a short lifespan, you may or may not feel the need to spend time ensuring code is clean and readable depending on your own level of comfort (because you're the only one who's going to see it, presumably).

On public projects with a theoretically infinite lifetime, like this one, you must write clean code. For the sake of those who come after you if not your own. You should use common sense and not write deliberately obscure code, but to cut down on code-review arguments and accommodate varying skill levels, please adhere to the following guidelines.

1. Choose Clear and Descriptive variable, function, and class names. Ideally, you should be able to read the code aloud and a non-coder nearby would be able to understand what the program is doing.
2. Avoid abbreviations and acronyms (this is relaxed for local variables within functions)
3. Use correctly spelled British English (like unity does, ie "behaviour" instead of "behavior")
4. Avoid over-long functions (especially in monobehaviour "Update"). This is relaxed for initialization and Awake functions;
5. Keep semantically related functions close together within the file if possible. Helper Functions should be defined immediately below the function that uses them.
6. If possible while adhering to the above rules, prefer short names over long ones (never at the expense of clarity!)
7. If a line runs off the edge of the screen or comes close to it, break it into multiple lines.
8. Use standard rules of indentation (use tabs to reflect nesting levels etc.);

### Architectural Standards
The-Cool-Tapes-Galaxy is a highly data-driven program. Since there is no defined limit on what kinds of data we will need to simulate, **Extensibility** is a major concern. To ensure extensibility, try to build your code with **modularity** in mind. 

Distinguish between objects that represent abstract elements, monobehaviours that attach to GameObjects and interact with the engine, and singleton Controllers. Each has a unique architectural role and follows different guidelines.

UI elements and networkBehaviours have certain standards enforced by the engine. For this reason, try to abstract out datastructures into non-monobehaviour scripts.

### Multiplayer Concerns
Keep in mind that this is a multiplayer game. Serious concessions must be made to networking concerns, even at the expense of other standards. All objects and datastructures that interact with the world (that could possibly cause desyncs) must have methods that will allow the server to keep them synchronized. Be sure you thoroughly understand unity networking concepts such as CMD commands and clientRPCs.

<a href="https://github.com/SkulkingScavenger/the-cool-tapes-galaxy/wiki/Guides">Back to Guides Home</a>