This section will review the commands that are provided with GSP. This is also intended to explain the exact functionality and idea behind each command.
Most commands have fields that are not case sensitive, and will automatically set text to lowercase when inputted.

# gsp-codename
Likely to be any OC-haver's best friend. The codename command tells the game to override all values to handpicked ones in a JSON file, and- if a character file IS found- that the resulting dialogue pool should add any lines from said file.
Please do note that any values written in the character file will overwrite all others. If you don't want this, remove the sections you want to be determined in a more natural manner.
If a player is not ingame, the command queues the player to be assigned this codename once ingame.

# gsp-getpersona
If the player is ingame, returns the personality value they were given. This can be used to check that personality was properly randomized, or if you simply want to know the file they pull from.

# gsp-personaswap
Either changes the player's personality to the given value, or queues it up to be applied in the next run.

# gsp-reloadtext
Clears all cached text and re-collects it. While good for making active changes, it can cause a notable stutter.

# gsp-rename
Changes the personal name, AKA the name that the player refers to themself as. This is the name they will use when introducing themself, but is only shown on other screens if the display name is empty.
If no player exists, it is queued to the run settings.

# gsp-display
Changes the display name, AKA the name that the player is referred to in their own chip interface.
If no player exists, it is queued to the run settings.

# gsp-addtrait
Assigns a trait to the player. It should be noted that some traits can affect the player in ways that can make the game more or less difficult, as well as can remove body parts.
If no player exists, it is queued to the run settings. Traits are unique in that the player can have many at once.

# gsp-deletetrait
Removes a trait from the player. This will not recover any connected injuries, if applicable, only removing the flag that tells the code they are present.
If no player exists, it is queued to the run settings. Traits are unique in that the player can have many at once.

# gsp-changeid
Changes the ID number of the player. This must be a valid integer, and displays in the WoundView and in certain cutscene dialogue.
If no player exists, it is queued to the run settings.

# gsp-changeage
Changes the age of the player. This has no effect beyond cosmetic.

# gsp-changeheight
Changes the height of the player. In the main game, it is exclusively cosmetic for the WoundView. In GSP, it does tweak the actual ingame size and space between sprites. Be cautious- some values may have odd results.

# gsp-changevers
Changes the version number that is displayed on the WoundView screen.

# gsp-pausethoughts
Swaps the pause quotes function for a selection of "pause thoughts", which are instead intended to be the internal dialogue of the player. If pause thoughts were enabled, this command instead disables them.