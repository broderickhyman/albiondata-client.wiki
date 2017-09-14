Event Type: 20

Description: Basically everything which holds items (bank, chests, inventory, equipped items) are regarded as "containers". Each container has a unique UUID. This event is trigged, when contents of the container have been changed by the player, i.e. by moving them.

Note: If you move something from one container to the other, you only see the container changed at the target container.

## Example Output
```
map[0:335 1:8 2:[122 51 -67 -80 -91 -92 -73 68 -66 -65 -18 99 24 46 -65 117] 3:11 252:20]"
```

## Fields
* 0=ID of object in container. This may be related to some unity object ID, since the ID stays the same if you move an item between different containers
* 1=Position which changed, beginning at 0
* 2=ID of container
* 3=Move counter. It corresponds to the move counter in the *Move Item* operation.
