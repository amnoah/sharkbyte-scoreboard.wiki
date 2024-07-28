sharkbyte-scoreboard is a [PacketEvents](https://github.com/retrooper/packetevents) addon built for 2.4.0 or later. It streamlines the process of creating scoreboards!

The current system should be rather optimized, only sending updates when required and sending packets at once instead of separately.

### Using sharkbyte-scoreboard

For information on how to shade sharkbyte-scoreboard into your project, please go to the [Shading wiki page](https://github.com/amnoah/sharkbyte-scoreboard/wiki/Shading).

For information on how to use sharkbyte-scoreboard, please go to the [Usage wiki page](https://github.com/amnoah/sharkbyte-scoreboard/wiki/Usage).

For examples of how to program using sharkbyte-scoreboard, please go to the [Example wiki page](https://github.com/amnoah/sharkbyte-scoreboard/wiki/Example).

### Features

- Unlimited characters on 1.18+.
- 40-character limit on 1.8 - 1.17.2.
- Simple and lightweight.
- Can hide score numbers on 1.20.3+.

### Limitations

Due to 1.8 - 1.20.2 support being a bit of an afterthought, it uses a non-optimal system for those versions. Optimally a team-based scoreboard solution would be used on those versions, but sharkbyte-scoreboard uses a player-based system due to being designed for 1.20.3+. This means that you cannot have duplicate lines on the scoreboard or they will be removed.