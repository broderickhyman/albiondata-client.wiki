# Event "Container Changed"

Basically everything which holds items (bank, chests, inventory, equipped items) are regarded as "containers". Each container has a unique UUID. This event is trigged, when contents of the container have been changed by the player, i.e. by moving them.

## Example Output
```
map[0:335 1:8 2:[122 51 -67 -80 -91 -92 -73 68 -66 -65 -18 99 24 46 -65 117] 3:11 252:20]"
```

## Fields
* 0=ID of object in container
* 1=Position which changed, beginning at 0
* 2=ID of container
* 3=some counter?
