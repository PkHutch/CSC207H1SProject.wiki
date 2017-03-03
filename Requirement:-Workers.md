# Actions

### Receive Order

Takes a command from the server and execute it according to which specific worker you are.

# Attributes

###Is_Working

A boolean attribute that determines whether a worker is currently partaking in a job at this moment

# Description

An abstract class that's meant to be the template of the specific workers.

# Inheritance

### Picker

The picker moves around fascias when receiving orders from the server

### Sequencer

The sequencer receives order from the server and places them in the chronological order for shipping.

### Trucker

The trucker only check if the truck is full; when it is ready to leave, it signals the server, leaves a log, and it (?)leaves.