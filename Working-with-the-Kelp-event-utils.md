This tutorial teaches how event handling is changed when using Kelp.

## Using `@EventHandler`
Of course, you can still use the standard way of handling events:
```java
@EventHandler
public void handlePlayerInteraction(PlayerInteractEvent event) {
  // handle your event
}
```
But your class does not have to implement the `Listener` interface anymore. You can use this annotation wherever you want without registering it. You only have to register all listeners in a package once on plugin startup (in your `onEnable()` method):
```java
injector.getInstance(EventHandlerRegistration.class).initialize("de.pxav.artifactId");
```

## Using `@Subscribes`
Methods annotated with `@Subscribes(eventClass)` are executed every time one of the given events is triggered. This allows you to reuse them in your code if you only have simple operations in it. Example:

```java
@Subscribes({PlayerJoinEvent.class, PlayerQuitEvent.class})
public void updateOnlineCount() {
  kelpServer.getOnlinePlayers().forEach(current -> {
    current.sendBossBar("Online players: " + kelpServer.getOnlinePlayers().size());
  });
}
```
This method updates the player count in the boss bar of all players on the server.

Similar to the normal event handlers, subscriptions have to be registered once for a package:
```java
injector.getInstance(KelpEventRepository.class).detectSubscriptions("de.pxav.artifactId"); // (your package names)
```

Currently, methods annotated with `@Subscribes` may not have any parameters. For the next release, it is planned to implement a `SmartInject` system allowing to use `KelpPlayer` variables when listening to `PlayerEvents`, and so on. 

## Dynamic event registration
You can also create new event handlers (and unregister them) during the server runtime using the `KelpEventRepository`:
```java
eventRepository
      .listen()
      .to(PlayerInteractEvent.class)
      .expireIf(event -> {
        PlayerInteractEvent interactEvent = (PlayerInteractEvent) event;

        if (interactEvent.getClickedBlock() == null) {
          return false;
        }

        return interactEvent.getClickedBlock().getType() == Material.EMERALD_BLOCK;
      })
      .handle(event -> {
        PlayerEvent playerEvent = (PlayerEvent) event;
        playerEvent.getPlayer().getItemInHand().setType(Material.EMERALD);
      });
```

The `handle` method returns a UUID, which can be used to unregister the listener:
```java
eventRepository.removeListener(listenerId);
```