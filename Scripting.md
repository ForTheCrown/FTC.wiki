## Running Scripts
### By command
```
/scripts run <script name> [function name]
```
- `<script name>` - The script's file path within the `scripts` directory, you can use tab completions to find the one you're looking for.  
- `[function name]` - An optional argument for the name of the function within the script to call.  
    
You can also execute raw JavaScript code by using the `eval` command like so:
```
/scripts eval <java script code>
```

#### Examples:
```bash
# Simply runs the script file, not calling any methods
/scripts run path/to/script.js

# Evaluates the script file like above, and after executes
# The method named 'methodName'
/scripts run path/to/script.js methodName

# Simply executes the raw JavaScript that's passed to it
/scripts eval let x = 0; let y = 1; print(x + y);
```

### From Java code
```java
// Import script package
import net.forthecrown.core.script2.*;

// This name is the script's relative path within the scripts directory
// and it should end in '.js'
String scriptName = /* Acquire it somehow */

// Create an unloaded script
Script script = Script.of(scriptName);

// This reads the script file and then evaluates it
script.load();

// Invokes a method with the given parameters,
// If the function has no parameters, don't give this function any either
// The returned result may or may not be a failed result, you can check 
// with result.error().isPresent();
ScriptResult result = script.invoke("aMethodName", param1, param2);

// The result of the function invocation. If it's empty it means the function
// either returned null or returned nothing
Optional<Object> resultOptional = result.result();
```
## Loader
`scripts/loader.json` is a JSON file that is used to load scripts automatically. Using the loader a script can be either kept constantly loaded or only loaded during a specific period.  
Example of the JSON:
```json
{
  "script_key": "path/to/script.js",
  "other_script": {
    // DD.MM Format of the period range where 
    // this script is loaded
    "period": [ "01.12", "31.12" ],
    "script": "path/to/script.js"
  },
  "third_script": {
    // This script will only be loaded for the 1 day
    "period": [ "01.07" ],
    "script": "path/to/script.js"
  }
}
```
If a script is not intended to be automatically loaded, do not add it to the `loader.json`
## Inbuilt Objects
FTC's scripts come with 2 inbuilt objects, these are the `scheduler` and `events` objects, 
read more about them here:
- [Event Listeners](https://github.com/ForTheCrown/FTC/wiki/Listening-to-Events)
- [Scheduler](https://github.com/ForTheCrown/FTC/wiki/Task-Scheduling)
## Inbuilt types
All scripts created by using FTC's scripting abstractions will have the following types built into them.
- `org.bukkit.Bukkit`
- `org.bukkit.Location`
- `org.bukkit.enity.EntityType`
- `org.bukkit.Material`
- `net.kyori.adventure.text.Component`
- `net.kyori.adventure.text.format.NamedTextColor`
- `net.kyori.adventure.text.event.ClickEvent`
- `net.kyori.adventure.text.event.HoverEvent`
- `net.kyori.adventure.text.format.Style`
- `net.kyori.adventure.text.format.TextDecoration`
- `net.forthecrown.utils.text.Text`
- `net.forthecrown.utils.Util`
- `net.forthecrown.utils.Cooldowns`
- `net.forthecrown.utils.inventory.ItemStacks`
- `net.forthecrown.utils.math.Bounds3i`
- `net.forthecrown.utils.math.WorldVec3i`
- `net.forthecrown.utils.math.WorldBounds3i`
- `net.forthecrown.utils.math.Vectors`
- `net.forthecrown.user.Users`

Any other classes must be imported using the `Java.type()`, as an example, We can import the `List<E>` class:
```js
var List = Java.type("java.util.List");
var createdList = new List(12);
```
If you attempt to access a class without first importing it using the above-shown method, it will cause errors as the script engine will not be able to find the class.  
  
On top of this, the script engine also comes with a built-in `Log4J` logger which you can call like so:
```js
logger.info("Logger message, argument: {}", argument);
```
## Extra
- [ScriptManager](../tree/main/src/main/java/net/forthecrown/core/script2/ScriptManager.java)
- [Script class](../tree/main/src/main/java/net/forthecrown/core/script2/Script.java)
- [Nashorn GitHub](https://github.com/openjdk/nashorn)
- [Nashorn Javadoc](https://www.javadoc.io/doc/org.openjdk.nashorn/nashorn-core/latest/org.openjdk.nashorn/module-summary.html)