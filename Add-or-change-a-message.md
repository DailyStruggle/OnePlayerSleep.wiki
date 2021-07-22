On startup or reload, the plugin looks for messages within the "messages" section of "messages.yml" and inserts all messages from each group into a lookup table for later. 

The names and number of messages are arbitrary, and the sum of chance values does not need to add up to 1.0

Any of the default messages can be changed or removed. Any new messages can be added within a list in the "messages" section, so long as the message name is unique to the list.

Each message contains: 
* "global" - what text to put in global chat, by default only within the same world
* "hover" - what text to show to user viewing the message. Placeholders refer to the sleeping player.
* "wakeup" - what text to put in global chat when kicking people out of beds
* "cantWakeup" - what to tell you when someone bypasses the wakeup call
* "chance" - the odds to select this message. Higher means more likely.

for example,

asdf:  
&nbsp;&nbsp;&nbsp;&nbsp;    global: "[username] is ded"  
&nbsp;&nbsp;&nbsp;&nbsp;    hover: "&eWake up!"  
&nbsp;&nbsp;&nbsp;&nbsp;    wakeup: "[username] says live!"  
&nbsp;&nbsp;&nbsp;&nbsp;    cantWakeup: "no"  
&nbsp;&nbsp;&nbsp;&nbsp;    chance: 2.0  