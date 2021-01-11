The plugin looks for messages within the "messages" section of "messages.yml" and inserts all messages into a lookup table for later. The names and number of messages are arbitrary, the sum of chance values does not necessarily need to add up to 1.0.

Any of the default messages can be changed or removed. Any new messages can be added within the "messages" section, so long as the message name is unique.

Each message contains: 
* "global" - what text to put in global chat, by default only within the same world
* "hover" - what text to show to user viewing the message. Placeholders refer to the sleeping player.
* "wakeup" - what text to put in global chat when kicking people out of beds
* "cantWakeup" - what to tell you when someone bypasses the wakeup call
* "chance" - a weight for how often to select this message.

for example,

asdf:  
&nbsp;&nbsp;&nbsp;&nbsp;    global: "[username] is ded"  
&nbsp;&nbsp;&nbsp;&nbsp;    hover: "&eWake up!"  
&nbsp;&nbsp;&nbsp;&nbsp;    wakeup: "[username] says live!"  
&nbsp;&nbsp;&nbsp;&nbsp;    cantWakeup: "no"  
&nbsp;&nbsp;&nbsp;&nbsp;    chance: 2.0  