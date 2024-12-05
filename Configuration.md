### Base config

```
{
  "defaultWorld": "overworld", # Specifies the default dimension when randomly teleporting without arguments.
  "countAttemptsTeleport": 5, # Number of random teleport attempts. Specify a lower value to reduce the load, but the success rate will be reduced.
  "cooldownSecondTeleport": 60, # Cooldown the main team.
  "throughLeaves": true, # Will tree foliage be excluded when teleporting? Increases the number of successful command executions.
  "firstJoinRTP": false, # If enabled, randomly teleports the player on the first visit.
  "blacklistWorld": false, # Blacklist of dimensions when choosing teleportation.
  "blacklistWorldList": [ # List of dimensions that will be blacklisted.
    "the_nether",
    "the_end"
  ],
  "rtpCommands": [ # Define a list of possible commands for random teleportation. Restart the server when used.
    "rtp"
  ],
  "heightWorlds": { # The maximum height of each world where space should be, by default it is 256 for each dimension.
    "the_nether": 120,
    "overworld": 256,
    "the_end": 256
  }
}