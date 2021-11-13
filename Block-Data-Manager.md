The API Spigot has for attaching data to blocks is, while useful, incomplete. RedLib seeks to offer an alternative to this with a simple API that allows you to add data to blocks that will last between restarts, gets moved if the block is moved, and gets deleted if the block is broken.

Using this API is incredibly simple. All you have to do is instantiate a `BlockDataManager`.

```java
private BlockDataManager manager;

@Override
public void onEnable() {
	manager = new BlockDataManager(this.getDataFolder().toPath().resolve("blocks.db"));
}

@Override
public void onDisable() {
	manager.saveAndClose();
}
```

You pass the constructor a path to the file where it will load all of its block data (in SQLite). Calling `saveAndClose` on the manager will save to the database and close the connection, so put it in your `onDisable`. If you want to save on an interval, you should call `save()`.

Once you have a BlockDataManager, you can use one of two methods to get a `DataBlock`, which is how you attach data to blocks. The first method is `getExisting(Block)`, which will return a `DataBlock` at that block, but only if it has data attached. The second method is `getDataBlock(Block)`, which will return the existing `DataBlock` at that block, or an empty one if it does not exist.

Note that you cannot store any types that are not primitives or strings directly in DataBlocks, so please serialize them.

With a `DataBlock`, you can attach data easily. Let's say you want to make a battery:

```java
Block block; //Assume this value is initialized
DataBlock db = manager.getDataBlock(block);
db.set("charge", 100);
```

This will set the `charge` value to 100. At any point later, you can check the value of this field like this:

```java
DataBlock db = manager.getExisting(block);
if (db != null) {
	int charge = db.getInt("charge");
}
```

And that's really all there is to it! You can attach any type that can normally be saved in YAML with Spigot, which includes lists, ItemStacks, and lists of ItemStacks.