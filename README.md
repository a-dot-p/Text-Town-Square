<img width="529" height="199" alt="image" src="https://github.com/user-attachments/assets/2bb65fa7-43ee-452d-9825-735a32d788ec" />


<img width="641" height="725" alt="image" src="https://github.com/user-attachments/assets/c66b9c02-3ca4-41a1-958c-c1ed9ec87d93" />
<img width="522" height="417" alt="image" src="https://github.com/user-attachments/assets/4734a15f-0cfd-47e0-9d0c-c9ab966828b1" />

# Text Town Square
This is a tool to make playing long-form text games of Blood on the Clocktower on Discord easy to setup and run.

Credit goes to the [Carat](https://github.com/JackKBroome/Carat_BOTC) bot in the Blood on the Clocktower [unofficial server](https://discord.com/invite/botc) for the general formatting & structure of text games on Discord. Text Town Square contains many features modeled after existing Carat commands.  

The tool uses [YAGPDB](https://yagpdb.xyz) bot instead, eliminating the need for hosting. 

Questions: contact `@awesomep` on Discord.

### Features
* built-in commands: all actions are integrated via buttons and menus. 
* send a shuffled bag of characters to all players
* run as many games as you want simultaneously
* slash command shortcuts for most used commands
* recruit and set up seat order at once
* manage life & death status and dead votes
* add and remove players (substitutions or Travellers)
* nominate, vote, add accusations & defenses
* set hourly reminders, quickly send a message to all ST threads
* get a game state json for clocktower.live usage

# Setup

## 1) Add YAGPDB
If your server doesn't have it, add [YAGPDB](yagpdb.xyz). Go to [its control panel](https://yagpdb.xyz/manage) and go to Custom Commands.

In Discord, make sure it has the permissions to add roles, create & manage threads (including private), delete threads, send messages, and pin messages. 

## 2) Add commands
You will need `5` command slots open to run Text Town Square (the max is 100 for free users). Add the 6th if you want slash commmand shortcuts, which can be found under the `/text` category. Add the commands through the links below:

###  Setup
1. [Setup](https://yagpdb.xyz/cc/K1m-PrZ5xS)

     **$\color{red}{\text{IMPORTANT:}}$** set the role restrictions at the bottom to **Mod** or **Admin** roles on your server. This command can be abused.
 
2. [Modals #1](https://yagpdb.xyz/cc/zgwGXaaZPM)
3. [Modals #2](https://yagpdb.xyz/cc/rIek8UP9S3)
4. [Responses #1](https://yagpdb.xyz/cc/ZWo3dI93oK)
5. [Responses #2](https://yagpdb.xyz/cc/bJd-69GBH1)

*Optional*

6. [Slash Command Shortcuts](https://yagpdb.xyz/cc/j4XLrAna1N)


## 3) Creating a game
I. Create a new channel for your text game. Also, create a channel for the kibitz if needed. (a private chat with spectators). **You can run as many games as you wish** (in separate channels)

II. Create a role for the Storyteller, players, and kibitz members. This can be an existing role, as long as no other text game is using them. 

III. Run the `/starttextgame` command to create the Town Square in the game channel. (remember, this command should be Mod or Admin only). 

IV. Players can now join the game using the `Join Game` option from the dropdown menu. The ST should select the `(ST) start game` option when ready to begin.

Players whisper by creating a thread through the dropdown menu, the `/text whisper` shortuct (if you added it), or the Discord private thread creator.

Nominations are made through the `Nominate` dropdown option or the `/text nominate` shortcut (if you added it). 

V. After the game is over, the ST should select the `(ST) end game` option to reset the game. 

### Notes
* make sure the YAGPDB role is higher than all roles it needs to give
* this uses the built-in database to store info. If you are storing anything using the database, make sure its User ID is not the same as the channel ID of any games you are running, otherwise items may be deleted. Any other values will not be affected.
* most important guardrails are in-place, but you may see errors if an option was used incorrectly. Error messages are WIP.
* a nomination thread needs to be created to be able to nominate (through the menus)
* the end game commands deletes all database values related to the game & **cannot** be undone.

### Changing Emojis
The default emojis used are 🪦 (death shroud) and 🗳️ (vote token). To change this, fill out the emoji options in the `/starttextgame` command. You only need to do this **ONCE**, after which it will remember for all future games.

***
# How to Use

## Setup
### Run the `/starttextgame` command
Options Explanation
* `game-channel`: this is the main channel where the text game takes place and all subthreads are created.
* `st-role`, `player-role`, `kibitz-role`: respective Discord roles for the Storyteller, players, and spectators. These should be unique for this game, if you have multiple games running at once
* `storyteller`, `script-name`: the Storyteller & the name of the script being run
* `player-count`: the desired player count, which can be adjusted later if needed.
* `shroud-emoji`, `vote-token-emoji`: enter an emoji (custom emojis allowed) to replace the default shroud (🪦) and vote token (🗳️) emojis. **You only need to enter this once** after which it is stored for all future games.

### Recruit players
* players join the game by selecting the `Join/Leave Game` option from the dropdown menu. The player gets the player role, and a Storyteller thread is created for all night actions.
  * the order of seats is **in Grimoire order**
  * the name entered will be your game nickname
  * to leave, use the same option and enter the seat you are in
* the Storyteller should select `(ST) start game!` when recruiting is over. Empty seats are automatically removed.
  * players can't join on their own after this
  * pressing start is **needed** to run further commands

### Sending characters
You can optionally send characters with the bot. Select the `(ST) send characters` option from the dropdown menu and enter the characters as instructed.
* characters are entered **per line**
* use the official spelling to ensure the icon appears properly (ie. `Amnesiac` instead of `amne`)
* select the spoiler checkbox to spoiler the character name and image.

## Gameplay
### Players
* whispering: Use the dropdown menu or `/text whisper` to create a private whisper thread.
* nominating: Use the dropdown menu or `/text nominate` to nominate a player. Enter an accusation that will be displayed on the nomination.
    * voting: use the dropdown menu on a given nomination to vote. If you check the private option, the vote won't be displayed but stored for the ST to see. Use the button that appears to optionally send to your ST thread.
    * editing accusation/defense: use `Edit Nomination` in the menu to update or add an accusation/defense. It automatically detects if you are the nominator or nominee.

* death status: Players can set themselves as dead and remove their vote token using the menu or `/text set-status`. The ST can override this as needed
* JSON: the `Get JSON` option outputs a game state json for use in clocktower.live (does not load with the script, only player names).

### Storyteller

**Basics** 
* use the menu option or `/text send-to-threads` to quickly message all ST threads and optionally ping the player
* use the menu option or `/text start-game-day` to create the daily nom thread and optionally edit the game channel's name.
* use the menu option or `/text manage-roles` to add users to kibitz or add a Co-ST. Use it again to remove users.
* use the menu option or `/text set-status` to override player's death and vote token status

**Reminders**

Use the menu option or `/text set-reminder`. Enter the reminder message ("Noms and whispers close") and the total duration when it ends in hours from now. Use the buttons that appear to choose when players get pinged. 

**Nomination Management**

* a vote history thread appears when players vote publicly, displaying all public votes
* private votes get stored automatically. Use the `(ST) see votes` option to cleanly see all votes in your kibitz channel. `(ST) count votes` also shows you all private votes.
* to count votes, enter the number of votes each player's vote counts for, seperated by a `;`
    * Ex. `1;1;1;0;0;1` counts the first 3 players votes as a yes, the next two as a no, and the last one as a yes
    * Ex. `-1;3;1` counts the first vote as -1, the second as 3, and the last as a normal yes (for use with characters like Bureaucrat, Banshee and Thief)
 * special symbols:
    * `-`: leaves the player's vote as-is on the public display. Use this to only count a few votes at a time.
    * `?`: displays a `?` as the player's vote for use with characters like Organ Grinder.
* `(ST) ping non-voters` pings all players who haven't publicly voted.

## Ending
* the ST should select the end game option in the menu once the game is complete. This removes all players' roles and the ST roles and deletes stored data.
* re-run `/starttextgame` to run again!

      












 
