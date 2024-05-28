# Config
```yaml
# The type of storage the plugin will use to store the value
# Available: YAML, SQLITE, MYSQL
storage-type: yaml

# The settings for each holder
#
# EXAMPLE SETTING
# holders:
#   money_daily: # The holder name
#     top: money # The top holder it will be based on
#     cron: "0/30 * * ? * * *" # The cron expression for the holder indicating when it will be reset
#
# CRON EXPRESSION
# You can use https://www.freeformatter.com/cron-expression-generator-quartz.html to generate the cron expression
# Here are some examples:
# - DAILY: 0 0 0 * * ? *
# - WEEKLY: 0 0 0 ? * 2 *
# - MONTHLY: 0 0 0 1 * ? *
# - HOURLY: 0 0 0/1 * * ? *
holders: {}

task:
  save:
    # How many entries should be saved per tick
    entry-per-tick: 10
    # How many ticks should the plugin wait before saving the leaderboard
    delay: 0
```

# Placeholders

The format is the same as [Topper's placeholders](https://github.com/HSGamer/Topper/wiki/Placeholders), put with the prefix `timedtopper_` instead of `topper_`

Example: `%timedtopper_money;top_name;1%`, `%timedtopper_money;top_rank%`

New `<type>` for TimedTopper:
- `remain_time`: Display the remaining time before the reset
  - `%timedtopper_money;remain_time%` Get the remaining time in millis of the holder `money`
  - `%timedtopper_money;remain_time;HH:mm:ss%` Get the formatted remaining time of the holder `money`
- `end_time`: Display the time when the leaderboard is reset
  - `%timedtopper_money;end_time%` Get the end time in millis of the holder `money`
  - `%timedtopper_money;end_time;HH:mm:ss%` Get the formatted end time of the holder `money`