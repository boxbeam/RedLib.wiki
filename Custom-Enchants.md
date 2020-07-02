Plugins will often find themselves wanting to add more functionality to tools. In most cases, this functionality is custom enchantments (though sometimes it's not). Whether it's explicitly enchantments or not, the Custom Enchantments library makes it easier than ever to create custom functionality for tools and armor.

To start, you need to make a class which extends `CustomEnchant<T>`. `<T>` is the type of Event the enchantment is activated by. Here's an example of how you can write a custom enchantment that would just say "hi" to a player when they break a block with an item enchanted with it.

```
public class TestEnchant extends CustomEnchant<BlockBreakEvent> {

	public TestEnchant() {
		super("Test", 1, EnchantTrigger.MINE_BLOCK);
	}

	@Override
	public void activate(BlockBreakEvent e, int level) {
		e.getPlayer().sendMessage("Hi");
	}

}
```

The most important thing to note is the call to the super constructor here. It gives 3 important pieces of information: The name of the enchantment, the max level, and the enchantment trigger.

The EnchantTrigger is what will call `activate` in your code when a certain thing happens. The `MINE_BLOCK` trigger will call `activate` when a player mines a block holding a pickaxe that has your custom enchant on it.

Once you've written the class defining the metadata and behavior of your custom enchantment, you can easily register and load it. You do this through the `EnchantRegistry` class. In your onEnable, you can do this:

```
@Override
public void onEnable() {
	new EnchantRegistry(this).registerAll(this);
}
```

This will create a new `EnchantRegistry` owned by your plugin, then search through the plugin's classes, loading all of your custom enchantments into itself.

When creating an EnchantRegistry, you can pass it a `Function<CustomEnchant<?>, String>` called the namer. The namer will be used to generate display names for enchants when they are applied to items. You can also simply pass a `String`, which will use it as a prefix to be prepended to enchantment names to create the display name. By default, it will simply prepend the light gray color to match vanilla enchantments.

After you've created an `EnchantRegistry` associated with your plugin, you can get it at any time with `EnchantRegistry.get(Plugin)`. You can use the `EnchantRegistry` to fetch enchantments you've created, and then apply them to items or test for their presence. Every enchantment has both a name and an ID, where the ID is just the lowercase name with underscores instead of spaces. The ID is auto-generated. For example, if your enchant's name is `Test Name`, the ID will be `test_name`. You can use `EnchantRegistry.getByName(String)` to fetch a custom enchant from the registry by its name _or_ ID. With that, you can apply it to an item:

```
ItemStack item; //Assume this is a valid item
CustomEnchant<?> ench = EnchantRegistry.get(this).getByName("test");
item = ench.apply(item, 1);
```

And just like that, we've applied the enchantment to your item at level 1.

If you want to check the level of a custom enchant on an item, you can simply call `ench.getLevel(item)`.

There is a special naming rule for custom enchants that have a max level of 1. Similarly to mending and infinity, enchantments which only have one level will not show a roman numeral next to their name.

There is also a special method to get all of the custom enchantments applied to an item. Calling this method will be faster than iterating each custom enchantment and calling `getLevel`. To get all of the custom enchantments on an item, in the form of a `Map<CustomEnchant<?>, Integer>`, you can call `EnchantRegistry#getEnchants`. This is useful for another method which allows you to combine enchantment maps similarly to how anvils combine enchantments in vanilla: `EnchantRegistry#combine`.

In case you want an enchantment which triggers on an event that doesn't have a trigger built into RedLib, you can make your own EnchantTrigger:

```
public class BlockDropTrigger implements EnchantTrigger<BlockDropItemEvent> {
	
	public static final BlockDropTrigger BLOCK_DROP_TRIGGER = new BlockDropTrigger();
	
	private BlockDropTrigger() {}
	
	@Override
	public void register(CustomEnchant<BlockDropItemEvent> ench) {
		new EventListener<>(ench.getRegistry().getPlugin(), BlockDropItemEvent.class, EventPriority.LOW, e -> {
			ItemStack item = e.getPlayer().getInventory().getItemInMainHand();
			int level = ench.getLevel(item);
			if (level > 0) {
				ench.activate(e, level);
			}
		});
	}
	
	@Override
	public boolean defaultAppliesTo(Material material) {
		return material.toString().endsWith("_PICKAXE");
	}
	
}
```

The `register` method's purpose is to register a listener to handle an enchantment which uses this trigger, and is called when the enchantment is registered into an `EnchantRegistry`. All it has to do is create a listener, determine if the enchantment is applied to the relevant item, and call `activate` with the level if it is.

`defaultAppliesTo` determines the item types that enchantments using this trigger can be expected to apply to. For example, an enchantment using the `MINE_BLOCK` trigger is most likely going to be applied to pickaxes.

This behavior can also be defined explicitly in the enchantment class, though, by overriding `appliesTo`. You can also set up incompatibilities by overriding `getIncompatible`. There is one last method that can be optionally overridden, and is only used in certain cases, called `deactivate`. Currently, this is only called for enchantments using the trigger `EQUIP_ARMOR`, and is called when a player unequips a piece of armor with the enchantment on it. You can also override the `getDisplayName` method, though it is recommended to use the namer rather than doing this.