### Creating example

This code will create a new scoreboard for the user that has the title "Example Scoreboard", a top line that says "This is a scoreboard!", and has numbers hidden.

```java
private Scoreboard scoreboard;

public void createScoreboard(User user) {
    scoreboard = new Scoreboard(user, "example", "Example Scoreboard", true);
    scoreboard.create();
    scoreboard.setLine(0, "This is a scoreboard!");
    scoreboard.display();
}
```

### Adding text example

This code will update all text on the scoreboard with the inputted string.

```java
public void updateAllText(String text) {
    scoreboard.setTitle(text);

    for (int i = 0; i < 15; i++) {
        scoreboard.setLine(i, text);
    }

    scoreboard.update();
}
```

### Removing text example

This code will remove the top line on the scoreboard.

```java
public void removeTopLine() {
    scoreboard.setLine(0, null);
    scoreboard.update();
}
```

### Destroying example

This code will destroy the scoreboard from the client's registry.

```java
public void destroyScoreboard() {
    scoreboard.destroy();
}
```