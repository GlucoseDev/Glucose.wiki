# Step 1: make the command class
Make your command class, in this example, we'll use `ExampleCommand`. It should implement the `CommandExecutor` class. Consider the example below
```java
import ml.glucosedev.glucoselib.command.CommandCaller;
import ml.glucosedev.glucoselib.command.CommandContext;
import ml.glucosedev.glucoselib.command.CommandExecutor;
import org.jetbrains.annotations.NotNull;

public class TestCommand implements CommandExecutor {
        @Override
        public void execute(@NotNull CommandContext commandContext) {
            // Code goes here
        }
    }
```

# Step 2: Sending messages to the player
In this example, I am going to send a message to the sender. Using `CommandContext` we can get the sender with `commandContext.getCaller();`

Example:
```java
@Override
        public void execute(@NotNull CommandContext commandContext) {
            CommandCaller caller = commandContext.getCaller();
        }
```

Then we can use the `caller.send();` method to send them a nice message

```java
@Override
        public void execute(@NotNull CommandContext commandContext) {
            CommandCaller caller = commandContext.getCaller();

            caller.send("You look very pretty today");
        }
```