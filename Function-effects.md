# All functions
**Disclaimer: this list is kept up-to-date with the latest version, old versions may not contain the same commands. Other functions marked as new may still be in testing therefore not available on the latest stable release. Use the help command to see the commands available in your version**

**Note: most functions are meant to be switches, calling it again with the same parameter will turn it off**

**Note: for more on cursed item, check the wiki page on this topic**

| Function | Type | Effect | Version | Intense |
| --- | --- | --- | --- | --- |
| Function name | Type of effect | Description of the effect | Exists since this version | Only work if intense mode is active |

The different types of functions are:

Action: This function has a direct effect only and each use has no direct impact on the curse
Setting: Those are usually ON / OFF or option based and serves to customize your curse, without applying an effect
Rule: Similar to settings, but are accompanied with punishments if broken

## WEARER ONLY FUNCTIONS

### Basic use and setting functions

| Function | Type | Effect | Version | Intense |
| --- | --- | --- | --- | --- |
| help | Action | Gives general information on the curse |  |  |
| tip | Action | Allows to see one of the curse tip you have not seen |  |  |
| tip reset | Action | Resets the list of seen tips |  |  |
| mistress [ID] | Setting | Makes the character with this ID a mistress regarding the curse, giving some more access |  |  |
| owner [ID] | Setting | Makes the character with this ID an owner, giving pretty much full access to the curse |  |  |
| commandchar [character] | Setting | Defines the character used for command, among four choices: # $ & !. Default: # |  |  |
| identifier [name] | Setting | Defines the identifier used by the curse for target you. Useful if multiple people have the same name in the room or if the nickname has been changed. Default: the character's name |  |  |
| nickname [ID] [Nickname] | Setting | Gives a nickname to the target, changing the name on your side only. If an owner changed a nickname, it will take precedence. Note that it is different from the Identifier function and only change the apparent name |  | X |
| deletenickname [ID] | Setting | Removes the nickname given by the function above |  | X |
| wardrobev2 | Setting | Gives access to the enhanced appearance menu. Default: OFF |  |  |
| eatcommands | Setting | Toggle to hide valid commands sent to manipulate your curse. Default: OFF |  |  |
| isclassic | Setting | Toggle if a disallowed message according to the rules is still sent, instead of blocked. Default: OFF |  |  |
| issilent | Setting | Curse messages are silent to all but the wearer. Doesn't hide whispered results for a wrong command. Default: OFF |  |  |
| forwardall | Setting | Allows you to receive all whispers from the curse sent to others. Default: OFF |  |  |
| restraintvanish | Setting | Removes cursed restraints when the curse is disabled. Useful for example when the curse is only active when an owner is here. Default: OFF |  |  |
| hidedisplay | Setting | Choose to hide who has the curse active in a chatroom (the icon above their head). Default: OFF |  |  |
| capture | Setting | Activates the capacity to be captured. When captured, you cannot leave a room for 5 minutes, and the one that captured you can summon you by beeping you from another room. Default: OFF |  | X |

### Information and advanced settings

| Function | Type | Effect | Version | Intense |
| --- | --- | --- | --- | --- |
| showstrikes | Action | Shows the number of time you have broken the curse in recent days. The number can also be modified by a mistress |  |  |
| blacklist [ID] | Setting | Adds or remove a given ID in your curse related blacklist. Note that it is NOT the blacklist of your character. The ID is the one in game |  |  |
| showblacklist | Action | Shows the accounts you have blacklisted for the curse |  |  |
| quickban | Action | Bans known recurrent trolls and your own blacklist in a room you are admin of |  |  |
| listsentences | Action | Gives the list of sentences you have at your disposal |  |  |
| talk [Target ID] [Sentence ID] | Action | When your speech is restrained, allows to use one of the preset sentences. For a better explanation, see the "Restricted speech" page |  |  |
| savecolors | Setting | Saves the colors used in all slots for when the curse reapply items |  |  |


### Fun functions

While not linked to the effect of the curse directly, those functions are available to those with it active

| Function | Type | Effect | Version | Intense |
| --- | --- | --- | --- | --- |
| draw [Number of cards] [Player] | Action | Draw cards from a 52 cards deck. If Player is empty, it draws for you |  |  |
| shuffle | Action | Shuffle the deck of cards |  |  |

|  | Setting |  |  |  |

## PUBLIC

Those functions are open to everyone to use on a cursed individual

| Function | Type | Effect | Version | Intense |
| --- | --- | --- | --- | --- |
| help | Action | Gives a link to this wiki page to have the list of functions |  |  |
| orgasmcount | Action | Indicates how many orgasms the curse wearer had, useful to ensure that she didn't play behind your back |  |  |
| respect | Setting | Forces the curse wearer to show respect, by disallowing speaking the person's name without saying "Miss" or "Mistress" before and by enforcing the need to kneel |  |  |
| punish | Action | Punishes the curse wearer, making her cry and adding a strike  |  |  |
| reward | Action | For good curse wearers, this removes a strike |  |  |
| edge | Action | Edges the target, putting a nice ahegao face on her. Doesn't interact with the pleasure bar |  |  |
| asylumtimeleft | Action | Allows to know how long the curse wearer has left in the Asylum, given in hours |  |  |
| readnote | Action | Allows one to read notes attached to the character |  |  |
| sendnote | Action | Puts a note on the curse bearer, that can be read by owners |  |  |
| nickname [Name] | Setting | Same as the user only function, allows to change your apparent name to the curse wearer. If using doll talk, it could be useful to set yourself a nickname 6 letters long or shorter |  | X |
| respectnickname | Rule | Forces the curse wearer to call you with your nickname, not your character name |  | X |
| blocknickname | Setting | Removes your nickname, and prevent it from being changed |  | X |
| allownickname | Setting | Restores the ability to have your nickname changed |  | X |
| capture | Action | If the target can be captured, captures her. It prevents her to leave a room for 5 minutes, and if you get inside another room, allows you to beep the victim to call her where you are, assuming she can |  | X |
|  | Setting |  |  |  |
|  | Setting |  |  |  |


## MISTRESS


### Basic
- kneel
- savecolors //Note: this save your current colors to have the curse reapply them
- showstrikes
- changestrikes [+/- nb strikes]
- cursereport
- mistress [a member number]
- enforce [a member number]
- public //Note: disables the public from using public functions
- deactivateonpresence [on/off] //Note: lifts all restrictions to allow for normal play while your mistress is there
- mtitle [number(optional)] [title to add/remove] //Note: adds a custom title for the given number in the list
- mtitle [respectnickname] //Note: toggle enforced for the nickname
- **Intense mode**: mnickname [MemberNumber] [Name] //Note: owners have priority over other nicknames
### Speech
- speech //Note: enables the word bans in place
- banword [the word itself] //Note: Don't forget to enable them first! (See command above)
- banbegging [on/off]
- banfirstperson [on/off]
- contractions //Note: disabled the use of contractions like I'll, she'll won't.
- dolltalk 
### Curses
- curseitem [group] //Note: curse any item of a given group (see the wiki page on the topic for the list of groups)
- **NEW** curseitem [group] [nb of hours] //Note: Curses a group for a given time (1 minute to 7 days)
- naked
- **NEW** clothed //Note: toggles off all clothing curses to reverse the naked command
- vibes
- collar
- mute
- mittens
- gag 
- blindfold 
- hood
- earplugs
- dildogag
- panties 
- screws 
- paws
- doublegag
### Configurations
- **NEW** loadpresetcurses [name] //Note: toggles on the cursed *groups* from the preset to the currently worn items
- **NEW** loadpreset [name] //Note: toggles on the cursed **items** from the preset
- **NEW** savepreset [name] //Note: saves the current item curses as a preset
## OWNER FUNCTIONS
### Basic
- note //Note: this attaches a note anyone can read to the wearer
- **Intense mode**: onickname [MemberNumber] [Name] //Note: owners have priority over other nicknames
- asylum [nb of hours] //Note: can be decimal or negative
- **NEW** sendasylum //Note: if the patient has time left on her timer, you can send her to the asylum entrance this way
- owner [a member number]
- otitle [Number] [Title]
### Configurations
- **New** resetorgasmcount
- **Intense mode**: sensdep //Note: locks the wearer's settings to disable examine + total sensdep
- reminderinterval [seconds] //Note: there is a minimum of 1 minute between them
- clearallreminders
- guestnotes //Note: enable the ability for others to attach notes to the wearer
- readnotes //Note: displays all the notes people attached to the wearer
- fullpublic //Note: turns mistress functions into public functions
- afk //Note: punishes the wearer for being afk if the afk timer is activated
- restrainplay //Note: this prevents the wearer from changing their mistresses/owners
- disablepunishments //Note: disables the curse-given punishments
- onlyonpresence //Note: disables the curse when your owner is not present
- **Intense mode**: maid //Note: Removes main hall maid release option
- **Intense mode**: leash //Note: turns on "leashing" so any owner can triple beep the user to force-pull then into a room
- **New Intense mode:** preventdc //Note: prevents the wearer from being able to reload to the main hall when tied inside a room (if the room exists after reloading)
- **New Intense mode:** meterlocked //Note: locks the arousal meter to automatic mode
- **New Intense mode:** meteroff //Note: locks the arousal meter to off mode (with or without activity)
- **New Intense mode:** blockooc //Note: prevents the wearer from using OOC in normal chat messages (allows whispers and emotes)
### Speech
- enforceentrymessage //Note:  Requires the wearer to be able to speak normally. Be mindful of banned words.
- clearwords
- entrymessage [sentence] //Note: all text after the word entrymessage will be taken
- **INTENSE V:** -restrainedspeech //Note: toggles restrained speech mode
- **INTENSE V:** -self //Note: changes the way %self% tags are replaced by a given text (default is "I") (restrained speech)
- **INTENSE V:** -target [id] [target] //Note: adds a target with the given id (restrained speech)
- **INTENSE V:** -sentence [id] [sentence] //Note: adds a sentence with the given id (restrained speech)
- **INTENSE V:** -listsentences //Note: shows the sentence and target ids of the wearer (restrained speech)
- **Intense mode**: forcedsay [sentence] //Note: all text after the word forcedsay will be taken. Requires the wearer to be able to speak.
- **Intense mode**: say [sentence] //Note: all text after the word say will be taken. Requires the wearer to be able to speak.
- **Intense mode**: fullmute //Note: blocks the wearer from sending normal chat messages
- **Intense mode**: enablesound
- **Intense mode**: sound ["oink", "meow", etc.] //Note: each letter specified will require it to be in order in the sentence, any other letter won't be accepted. (It accepts .',!?-) 
### Curses
- **New** forbidorgasm //Note: punishes the wearer for having an orgasm with the meter
- **New** blockorgasm //Note: prevents the meter from ever triggering an orgasm
- clearcurses //Note: clears all curses
- belt
- reminders //Note: enables/disables current set of reminders
- togglereminder [reminder] //Note: adds or removes a reminder from the list
### Built-in club rules
**IMPORTANT, THESE NEED TO BE ENABLED BY THE CLUB OWNER, AND ARE NOT DISABLED IF THE CURSE IS TURNED OFF
- **New** forcedlabor
- **New** remoteself
- **New** remoteblock
- **New** unlockself
- **New** keyblock
- **New** blockchange
## OWNERS/WEARER FUNCTIONS
### Information
- speechreport
- showmistresses
- showowners
- showenforced
- shownicknames
- configreport
- **NEW** listpresets
## CLUB OWNER FUNCTIONS
### Configurations
- ctitle [Number] [Title]
- **New** looseowner //Note: Enables access to built-in club rules for curse owners
- Intense mode: locknewsub //Note: prevents the wearer from collaring new subs
- **Intense mode**: lockowner  //Note: disables the ability to break a trial/collar
- **Intense mode**: locknewlover  //Note: disables the ability to have new lovers
