### sleep
'/sleep' without any arguments will call /sleep help

### sleep help
'/sleep help' - lists available commands based on your permissions

### sleep wakeup
'/sleep wakeup' - starts the wakeup task. This command is run with parameters when clicking a sleep message, though it can also be run on its own.

Relevant permission nodes:
* sleep.global
  _allow player to wake any world_

usage: 
* /sleep wakeup - wake the world you're in, using the last sleep message sent to the player
* /sleep wakeup [world] - random wake message from that world's list, sent from that world
* /sleep wakeup [world] [list] - random wake message from the list defined, sent from that world
* /sleep wakeup [world] [list].[message] - exact message by name, sent from that world

### sleep reload
'/sleep reload' - reloads settings and messages from configuration files.

Relevant permission nodes:
* sleep.reload
  _allow player to reload the plugin_

usage:
* sleep.global
  _allow player to wake any world_

### sleep test
'/sleep test' - allows operators to test announcement of messages and their response. Add parameters to test a specific world or message.
The world used for console commands is defined in config.yml
A console sending this command might see a message for each world in the sendTo list for the source world

Relevant permission nodes:
* sleep.test
  _allow player to run this command_

usage: 
* /sleep test - random message from the world you're in, using that world's list
* /sleep test [world] - random message from that world's list, sent from that world
* /sleep test [world] [list] - random message from the list defined, sent from that world
* /sleep test [world] [list].[message] - exact message by name, sent from that world


