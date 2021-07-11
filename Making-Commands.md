> **Currently in beta**
# Creating commands
## MyCommand Class
```java
import ml.glucosedev.glucoselib.command.Command;
import ml.glucosedev.glucoselib.command.CommandCaller;
import net.minecraft.ChatFormatting;

public class MyCommand implements CommandExecutor {
    @Command(
            name = "hello",
            description = "Simple hello world command",
            permission = "hello.hello"
    )
    public void execute(CommandContext context) {
        CommandCaller caller = context.getCaller();
        caller.send("Hello!");
        /* You can also use chat formatting */
        caller.send(ChatFormatting.GREEN+"Hello!");
    }
}
```
## Register the command
```java
public class MyPlugin {
    public void serverStartEvent(){
        Glucose.getCommandManager().registerCommand(new MyCommand());
    }
}
```