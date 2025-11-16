The entirety of this project is built around the `SBScoreboard` class. A `SBScoreboard` object represents the scoreboard of an individual player, meaning an object must be initialized for each player.

# Initializing a Scoreboard object

Each Scoreboard object represents an instance of a specific scoreboard for a specific user. The following are the values of the constructor broken down:

### Permanent values

- `user`: This is the PacketEvents user that this scoreboard belongs to. This is used to send packets.
- `internalName`: This is the name that the client will refer to the scoreboard as internally, never being shown. It must be uniquely named as the client can not have more than one scoreboard with the same internal name registered in its system. This can be a maximum of 16 characters in 1.17.2 and below, and infinite characters in 1.18+.

### Changeable values

- `title`: This is the title that the scoreboard will display. It can be up to 32 characters in 1.12.2 and below, and infinite characters in 1.13+.

## Constructor Usage

While you can construct each class independently (ModernScoreboard, Legacy13Scoreboard, and LegacyScoreboard), there exists a uniform way to do it that handles version checking for you. **Please note that this will not work on proxies as it uses server version checking to operate, which don't exist on proxies. On proxies, you should base this on client versions.**

By calling the `SBScoreboard#createScoreboard` constructor, you will have a version-appropriate scoreboard object made for you.

# Setup

### Registering and unregistering in the client

By calling the `create` method the scoreboard can be registered in the client itself. Calling this method more than once without removing the scoreboard may lead to the client disconnecting from the server.

By calling the `destroy` method the scoreboard can be unregistered in the client itself. Calling this method more than once without adding the scoreboard may lead to the client disconnecting from the server.

### Displaying Text

By calling the `display` method the scoreboard will be set as the current active scoreboard for the client. IMPORTANT NOTE: Versions 1.8 - 1.20.2 will not display a scoreboard unless a line has been set on it.

By calling the `update` method packets will be sent to the client to update all changed lines and/or a changed title. This should be called after usage of the `setLeftAlignedText`, `setRightAlignedText`, and `setTitle` methods.

# Modifying the scoreboard

### Changing left-aligned text

Using the `setLeftAlignedText` method you can modify the left-aligned text of a specific line on the scoreboard. The scoreboard can have up to 15 lines, allowing values of 0 to 14 as input for the index (0 is the top line, 14 is the bottom).

The text inputted can be up to 58 characters long on 1.8 - 1.12.2 (or 72 if you have danger mode enabled), and infinite characters long on 1.13+.

Inputting a value of null will remove all left-aligned text on that line, and if the line's right-aligned is also null it will remove the line from the scoreboard entirely.

### Changing right-aligned text

This is only a feature in 1.20.3+, it will have no effect in 1.20.2 and below.

Using the `setRightAlignedText` method you can modify the right-aligned text of a specific line on the scoreboard. The scoreboard can have up to 15 lines, allowing values of 0 to 14 as input for the index (0 is the top line, 14 is the bottom).

The text inputted can be infinite characters long.

Inputting a value of null will remove all right-aligned text on that line, and if the line's left-aligned is also null it will remove the line from the scoreboard entirely.

### Removing a line

If both your left aligned text and right aligned text are set to null, the line will be removed from the board.

### Changing the title

Using the `setTitle` method you can modify the title of a scoreboard. 

It can be up to 32 characters in 1.12.2 and below, and infinite characters in 1.13+.

# Danger Mode

On 1.8 - 1.12.2, there is a setting called "danger mode". Setting this to true will expand the maximum character count from 58 to 72 - but it will make sharkbyte-scoreboard no longer handle duplicate lines.

By default, vanilla Minecraft will remove duplicate lines from a scoreboard in these versions. sharkbyte-scoreboard reserves 14 characters to patch this, but I understand that this is a lot taken away considering the extreme limitations of legacy versions. So, you can disable this built-in system by using the `LegacyScoreboard` object and calling `LegacyScoreboard#setDangerMode(true)`. Just keep in mind that doing so will require you to make sure that no lines are duplicates as sharkbyte-scoreboard will no longer protect you.