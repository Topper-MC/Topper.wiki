# config.yml
> The main config of the plugin, which manages the `Top Holder` & other settings
```yaml
# This is where you add placeholders that the plugin will listen for values to store in the leaderboard
# Note that the placeholder should have its final value as a number (or else the leaderboard won't update)
# 
# You can add by adding to the section with the format "<name>: <placeholder>"
# This creates a new "Top Holder" with the name "<name>" and the placeholder "<placeholder>"
# You can add "[ONLINE]" before the "<placeholder>" to indicate that the holder should only get values when the player is online
# You can add "[ASYNC]" before the "<placeholder>" to indicate that the holder should get values asynchronously
# 
# For example, If you want to create two new leaderboards
# - "player_x" listens to the placeholder "%player_x%"
# - "player_y" listens to the placeholder "%player_y%" only when the players are online
# - "player_z" listens to the placeholder "%player_z%" only when the players are online and get values asynchronously
# Here is how it's set
# placeholders:
#   player_x: '%player_x%'
#   player_y: '[ONLINE] %player_y%' # add [ONLINE] before %player_y% to specify that this holder only gets the value from the placeholder when the player is online
#   player_z: '[ASYNC][ONLINE] %player_z%' # add [ONLINE] before %player_z% to specify that this holder only gets the value from the placeholder when the player is online, and it should get values asynchronously
placeholders: {}

# The formatters to display the value in the leaderboard
# This modifies how the value is shown in the leaderboard provided by the Top Holder
# You have to specify the Top Holder's name and formatting settings for it
# But you don't need to set all options, just use some necessary ones
# 
# formatters:
#   player_x: # The Top Holder's name
#     display-name: "Player X" # The display name of the leaderboard
#     prefix: "X " # The prefix before the value
#     suffix: " pt" # The suffix after the value
#     fraction-digits: 2 # How many digits after the decimal separator will be shown
#     decimal-separator: "." # The decimal separator between the integer part and the fractional part of the value
#     group-separator: "," # The separator between each three digits of the integer part
#     show-group-separator: false # Should the group separator be shown in the formatted value
formatters: {}

# The type of storage the plugin will use to store the value
# Available: YAML, SQLITE, MYSQL
storage-type: yaml

# The default display name if the player is not found in the leaderboard
null-display-name: '---'

# The default display value if the player is not found in the leaderboard
null-display-value: '---'

# Should the plugin load all 
load-all-offline-players: false

# Settings for the plugin's tasks
task:
  # Settings for the save task
  save:
    # How many entries (unique ids / players) will be saved in a single call ?
    entry-per-tick: 10
    # The delay between each calls
    delay: 0
  update:
    # How many entries (unique ids / players) will be updated in a single call ?
    entry-per-tick: 10
    # The delay between each calls
    delay: 0
```

# messages.yml
> Contain the messages the plugin used. You can change them to your language

# database.yml
> Contain the required settings for the connection to the SQL database

# sign.yml
> Store the locations of the `Top Signs` (Signs that show the top players) and a setting on how the signs show the players
```yaml
# The lines of the top signs
sign-lines:
- '&6&m               '
- '&b#{index} &a{name}'
- '&a{value} {suffix}'
- '&6&m               '

# The locations of the top signs
sign-entries: []
```

# skull.yml
> Store the locations of the `Top Skulls` (Skulls that show the top players)