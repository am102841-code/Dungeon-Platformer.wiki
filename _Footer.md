## Dev Log - started 12/26/25
### **Fixed Coins and Spikes to be functional - 12/24 and 12/25**

The Spike Class had a simple collision mechanism had many bugs and caused errors. The game felt unpolished with the lagging spikes and disoriented collisions. After redoing the full spike code, all the spikes with the health bar made each level even better. Additionally, the Coin Class had made the coins not show up on the screen so points were randomly added randomly causing confusion. The newly written Coin Class code made the golden circular coins have a clear purpose in the game, and it makes more room for future expansions like using coins to buy player skins or powerups. 

Full spike class code is in [Spike.py](https://github.com/am102841-code/Dungeon-Platformer/blob/main/Spike.py)

### **Added Dungeon Music Tracks to levels 1-5 - 12/25**

Many of my playtesters had suggested the addition of background music in all of the levels. All the music tracks used are diverse and give off a dungeon theme when used in the game. All of the music files are the mp3 files. 

Music Tracks: 
[music.mp3](https://github.com/user-attachments/files/24351838/music.mp3)
 [music2.mp3](https://github.com/user-attachments/files/24351839/music2.mp3)
 [music3.mp3](https://github.com/user-attachments/files/24351837/music3.mp3)
 [music4.mp3](https://github.com/user-attachments/files/24351842/music4.mp3)
 [music5.mp3](https://github.com/user-attachments/files/24351843/music5.mp3)

### **Made the game menu more themed with images and color changes - 12/26**

The game menu has a grey background compared to the light blue background from before. Additionally, the button colors are now a grey color that fits with the dungeon theme. The text color also is changed from orange to light grey. 

### **Added Character button and page - 12/29** 

To implement character selection rather than just one knight, there is going to be a page with 4-5 different characters to choose from. Some characters may include knight, wizard, witch, werewolf, healer, and zombie. Each with its own abilities, modifiers, and attributes stored in classes. For instance, a healer might have more health than a regular knight, or a witch can cast spells similar to a wizard. 

Code so far is in [CharacterSelection.py](https://github.com/am102841-code/Dungeon-Platformer/blob/main/CharacterSelection.py)

### **Implemented three different characters - 12/30 and 1/1** 

The two new characters are the Wizard and Knight. The previous knight sprite is now the archer, so there is a new knight. Future characters may include a werewolf, zombie, and slime. The player needs to select a character from the menu before playing any of the levels including the tutorial level. 