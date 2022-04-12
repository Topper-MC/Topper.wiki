# Definition
- `<holder>`: The name of the Top Holder (stores the values for the leaderboard), defined in [config.yml](https://github.com/HSGamer/Topper/wiki/Config#configyml)
- `<index>`: the index of the leaderboard, start from 1
- `<type>`: The type of the placeholders. Available types:
  * `top_name`: the name of the player at the `<index>`
  * `top_value`: the value of the player at the `<index>`
  * `top_value_raw`: the value, without formatting, of the player at the `<index>`
  * `top_rank`: the rank of the player
  * `value`: the value of the player
  * `value_raw`: the value, without formatting, of the player
# Format
- `%topper_<holder>;<type>%` for `<type>` that does not require `<index>`
- `%topper_<holder>;<type>;<index>%` for `<type>` that requires `<index>`
# Example
* `%topper_player_x;top_name;1%`: Get the name of the player at the first rank of the leaderboard provided by the Top Holder `player_x`
* `%topper_player_x;top_rank%`: Get the rank of the player from the leaderboard provided by the Top Holder `player_x`