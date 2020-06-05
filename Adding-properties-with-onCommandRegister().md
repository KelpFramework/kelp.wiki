You can give properties to each command to make development easier and save code lines. This tutorial teaches you how to use the `onCommandRegister()` method to apply these properties.

## What is `onCommandRegister()`?
It is a method that is executed only once in the application runtime: on the application startup when the commands are registered. Thus is can be used to define properties or do other things, which have to be done to initialize or load certain features needed for the command.

The advantage of making an extra method for such purposes instead of doing it via an annotation is that you can dynamically load the properties and for example make permissions and aliases configurable.

For increased readability it is recommended to put the method above the `onCommand()` method itself.

**Note:** Properties are saved in the `KelpCommand` object for each command and are only defined once in the runtime. So **it is necessary** to put an `@Singleton` above a command class if you want to use the property-feature.

## Adding a command description
You can give each command a description to clarify what the command is meant for. It is recommended to include a description of commands.

An example of how this could look like:
```java
@Override
public void onCommandRegister() {
  description("This command allows you to test the plugin.");
}
```

## Adding permissions 
You can require a permission which is needed to execute a command. This permission is only checked if you have either selected `ExecutorType.PLAYER_ONLY` or `ExecutorType.PLAYER_AND_CONSOLE` and the command is executed by a player.

Use `permission(String permission)` to add the permission like this:
```java
@Override
public void onCommandRegister() {
  permission("command.test");
}
```


## Adding aliases
Aliases are currently only available for main commands. It is also planned to integrate this feature to subcommands, but at the moment you have to create separate command classes.

There are multiple methods to add aliases:
* `setAliases(Collection<String> aliases)`: Set multiple aliases and overwrite all other aliases that have been added before.
* `setAliases(String... aliases)`: Set multiple aliases and overwrite all other aliases that have been added before.
* `addAliases(String... aliases)`: Add multiple aliases. This does not overwrite aliases, which have been added before.
* `addAliases(Collection<String> aliases)`: Add multiple aliases. This does not overwrite aliases, which have been added before.
* `removeAlias(String alias)`: Remove a single alias. 
* `removeAliases(String... aliases)`: Remove multiple aliases.
* `removeAliases(Collection<String> aliases)`: Remove multiple aliases.

An example would be: 
```java
@Override
public void onCommandRegister() {
  addAlias("helloWorld");
  addAliases("alias1", "alias2");
}
```

## Change default messages
As you might have realized, there are default messages when you for example set the executor type to `PLAYER_ONLY` and the command is executed by a console. Or if a player does not have sufficient permissions.

You can change these messages to fit your style by simply using the following methods:
* `noPlayerMessage(String message)`: Sets the message, which is sent when a console executes a command which is meant only for players.
* `noConsoleMessage(String message)`: Sets the message, which is sent when a player executes a command which is meant only for the console. 
* `noPermissionMessage(String message)`: Sets the message which is sent to a player when they have insufficient permissions.

As you can see in this example, color codes are also accepted:
```java
@Override
public void onCommandRegister() {
  noPermissionMessage("§8[§c!§8] §7You do not have enough permissions!");
  noPlayerMessage("§8[§c!§8] §7You have to be a player for this command!");
  noConsoleMessage("§8[§c!§8] §7This command can only be executed by the console!");
}
```

## Custom parameters
Custom parameters are parameters given by the player. For example:
```
/setup deathHeight 70
```
In this case `70` is a custom parameter as its value can vary and is consumed by the subcommand `deathHeight`.
By default these parameters are ignored. If you want to handle them in your command or subcommand, you can enable them with the following method:

* `allowCustomParameters(boolean allow)`

An example would be:
```java
@Override
public void onCommandRegister() {
  allowCustomParameters(true);
}
```
In most cases it only makes sense to use `true` as a value, as `false` is the default value.

## Reset argument count
If you have complex command structures with nested subcommands you will have trouble with the argument numbers - especially if you add a subcommand in between. Let's look at this example command:

```
no arg       arg 0    arg1   arg2 arg3  arg4
/permissions setGroup player pxav Owner LIFETIME
```
You have lots of arguments here. If you are in the class of the `player`-subcommand you have to start at `arg[2]` to query the custom parameters. This reduces readability for other developers as they have to know the entire command structure to figure out which argument to use for which parameter. So it would be more logical to start to count from zero again. In this case, this would mean that `arg[2]` becomes to `arg[0]`, `arg[3]` becomes to `arg[1]`, etc.

To achieve this you can use the following method:
* `argumentsStartFromZero(boolean value)`
