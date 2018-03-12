# Commands
## Speaker
Sets the name of the current speaker.
* `speaker|speakerName`: Sets the speaker to `speakerName`.
* `speaker|`: Removes the current speaker to imply narration.
## Text
Displays a line of text to the player.
* `text|lineOfText`: Displays `lineOfText` to the player.
## SpeakerText
Sets the name of the speaker and displays text. `speakertext|speakerName|lineOfText` is equivalent to 
```
speaker|speakerName
text|lineOfText
```
## TextBlock
Displays multiple lines of text to the player.
```
textblock
    lineOfText1
    lineOfText2
    lineOfText3
[end]
```
is equivalent to
```
text|lineOfText1
text|lineOfText2
text|lineOfText3
```
## Portrait
Sets the portrait on a particular side.
* `portrait|portraitName|side`: Sets the portrait on the side denoted by `side` (R or L) to the image found at `Assets\Resources\Characters\portraitName.png`.
* `portrait||side`: Removes the portrait on the side denoted by `side` (R or L).
## Background
Sets the background image.
* `background|backgroundName`: Sets the background to the image found at `Assets\Resources\Backgrounds\backgroundName.png`.
* `background|`: Sets the background to black.
## Link
Links the current script to another script.
* `link|anotherScript`: Halts execution of the current script and begins execution of the script found at `CharacterScripts\anotherScript`.
## AddPoints
Adds/subtracts love points to the specified character
* `addpoints|characterName|points`: Adds `points` love points to `characterName`.
NOTE: `characterName` must equal `Java`, `JS`, `C++`, `C#`, `HTML`, or `Python`.
## Prompt
Prompts the player for a decision and executes commands according to their choice.
```
prompt
    choice1
        commands
    [end]
    choice2
        commands
    [end]
[end]
```
The above code would give the player a choice between "choice1" and "choice2". It would then execute the commands associated with their choice.
## DateCheck
Checks for whether a date is possible with the specified character. If it is, begins the date.
* `datecheck|characterName`
NOTE: `characterName` must equal `Java`, `JS`, `C++`, `C#`, `HTML`, or `Python`.