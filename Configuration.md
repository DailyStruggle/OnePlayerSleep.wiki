### sleepDelay:
Time, in ticks, to delay the task of passing of night.
If night is not passed, weather is cleared after 2x this amount.

### startTime: 
Earliest time players are allowed to get in bed. Must be greater than 12010 to have an effect

### stopTime: 
Latest time players are allowed to get in bed. Must be less than 23992 to have an effect.
This also determines when time stops turning.

### increment: 
amount of time to increment by, per server tick.
To get instant night passing, just set this much higher.

### sleepCooldown: 
cooldown (in ms) after getting in bed, until a player can get in bed again.
helps to prevent message spam

### kickFromBed: 
whether to fully kick a player from a bed on wakeup call
setting to false lets players stay in bed but time passing is still cancelled

### randomPerPlayer: 
whether to randomize the message for every player instead of randomizing once and distributing to all players.
this makes contextual wakeup messsages kind of impossible, but it helps randomize wakeup messages

### resetAllStatistics: 
whether to reset the TIME_SINCE_REST statistic for every player on sleep task
setting to true should help prevent phantom spawns, while setting to false requires each player to sleep to reset their own rest statistic to stop phantom spawns

### doOtherWorlds: 
option to show sleep messages to other worlds and to sync all worlds on sleep task
also syncs weather between worlds to make sleeping consistent.

### doOtherDimensions: 
option to show sleep messages to players in worlds containing the same name, regardless of dimension

### useSleepingIgnored: 
option to do or don't consider sleepingIgnored player flag. With essentialsX, an _afk_ player would have sleepingIgnored set to _true_ and therefore OnePlayerSleep would skip them when considering whether to give them a message.

### version: 
used to check if config file needs to be updated.
The old config.yml is automatically backed up before making a new one.
don't touch.