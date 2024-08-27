The entirety of this project is built around the `Scoreboard` class. A `Scoreboard` object represents the scoreboard of an individual player, meaning an object must be initialized for each player.

# Initializing a Scoreboard object

Each Scoreboard object represents an instance of a specific scoreboard for a specific user. The following are the values of the constructor broken down:

### Permanent values

- `user`: This is the PacketEvents user that this scoreboard belongs to. This is used to send packets.
- `internalName`: This is the name that the client will refer to the scoreboard as internally, never being shown. It must be uniquely named as the client can not have more than one scoreboard with the same internal name registered in its system. This can be a maximum of 16 characters in 1.17.2 and below, and infinite characters in 1.18+.

### Changeable values

- `title`: This is the title that the scoreboard will display. It can be up to 32 characters in 1.12.2 and below, and infinite characters in 1.13+.
- `showNumbers`: This value is only read in 1.20.3 and above. If true, the scoreboard will display numbers alongside lines. If false, the scoreboard will hide the numbers on the scoreboard.

# Setup

### Registering and unregistering in the client

By calling the `create` method the scoreboard can be registered in the client itself. Calling this method more than once without removing the scoreboard may lead to the client disconnecting from the server.

By calling the `destroy` method the scoreboard can be unregistered in the client itself. Calling this method more than once without adding the scoreboard may lead to the client disconnecting from the server.

### Displaying Text

By calling the `display` method the scoreboard will be set as the current active scoreboard for the client. IMPORTANT NOTE: Some versions will not display a scoreboard unless a line has been set on it.

By calling the `update` method packets will be sent to the client to update all changed lines and/or a changed title. This should be called after usage of the `setLeftAlignedText`, `setRightAlignedText`, and `setTitle` methods.

# Modifying the scoreboard

### Changing left-aligned text

Using the `setLeftAlignedText` method you can modify the left-aligned text of a specific line on the scoreboard. The scoreboard can have up to 15 lines, allowing values of 0 to 14 as input for the index (0 is the top line, 14 is the bottom).

The text inputted can be up to 40 characters long on 1.8 - 1.17.2, and infinite characters long on 1.18+.

Inputting a value of null will remove all left-aligned text on that line, and if the line's right-aligned is also null it will remove the line from the scoreboard entirely.

### Changing right-aligned text

This is only a feature in 1.20.3+, it will have no effect in 1.20.2 and below.

Using the `setRightAlignedText` method you can modify the right-aligned text of a specific line on the scoreboard. The scoreboard can have up to 15 lines, allowing values of 0 to 14 as input for the index (0 is the top line, 14 is the bottom).

The text inputted can be infinite characters long.

Inputting a value of null will remove all right-aligned text on that line, and if the line's left-aligned is also null it will remove the line from the scoreboard entirely.

### Changing the title

Using the `setTitle` method you can modify the title of a scoreboard. 

It can be up to 32 characters in 1.12.2 and below, and infinite characters in 1.13+.