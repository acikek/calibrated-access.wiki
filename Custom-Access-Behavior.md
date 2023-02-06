You can add custom behavior when players access certain blocks with the API.

Implement the `RemoteAccessed` functional interface to create a listener for the associated event. Note that the event itself is an implementation detail. Use the `CalibratedAccessAPI#registerListener` methods to register the listener for a specific block. For example:

```java
CalibratedAccessAPI.registerListener(Blocks.LEVER, (world, player, pos, state, remote, remoteStack) -> {
    world.setBlockState(pos, state.with(Properties.POWERED, !state.get(Properties.POWERED)));
    return RemoteUseResults.success();
});
```