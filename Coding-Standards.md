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

//in defiance of unity's example, fields are camelCased because as far as the user is concerned, they're variables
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
* if comments are necessary, they should state clearly their reason for being and under what 
* circumstances they should be updates or removed.
* Use common sense and correct english
*/

```