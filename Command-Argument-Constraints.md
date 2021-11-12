Sometimes, the type of an argument just isn't specific enough. You will occasionally need to limit a type further. A common example is limiting numeric inputs to be within a certain range. With Command Argument Constraints, this is incredibly simple.

There are built-in constraints for all of the numeric types already. If you want to limit the range of an int argument, you can do so like this:

```
example int<1,100>:num {
	help Example
	hook example
}
```

This will limit the range of inputs for the `num` argument to be numbers from 1 to 100. You can additionally use constraints like `<,100>` and `<100,>` to limit to ranges up to a number, or above a number, respectively.

You can also define constraints for your own argument types. To do so, just call `constraint` on a defined ArgType. For example, you might want to make an ArgType for World which allows you to constrain which environments can be selected with a given command. Here's how that would look:

```java
ArgType<World> worldType = new ArgType<>("world", Bukkit::getWorld).tabStream(c -> Bukkit.getWorlds().stream().map(World::getName))
	.constraint((sender, constraint, world) -> world.getEnvironment().name().equalsIgnoreCase(constraint));
```

By calling `constraint` and passing a lambda which takes the constraint string and the object being checked, we can now allow the use of constraints on the type:

```
freeze world<nether>:world {
	help Freeze a world
	hook freeze
}
```

Now, this command will only be able to be run passing a nether world as an argument.