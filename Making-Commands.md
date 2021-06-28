**Currently in beta**
# Creating commands
```java
package ml.glucosedev.glucose.commands.glucose;

import ml.glucosedev.glucose.Glucose;
import ml.glucosedev.glucoselib.command.Command;
import ml.glucosedev.glucoselib.command.CommandCaller;
import net.minecraft.ChatFormatting;

public class MyCommand {
    @Command(
            name = "hello",
            description = "Simple hello world command",
            permission = "hello.hello"
    )
    public void glucoseCommand(CommandCaller caller) {
        caller.send("Hello!");
        /* You can also use chat formatting */
        caller.send(ChatFormatting.GREEN+"Hello!");
    }
}
```