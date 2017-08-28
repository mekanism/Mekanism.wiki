Hey! If you're visiting this page, I'm assuming you're a mod developer attempting to add some recipes to the Mekanism recipe list. The following will be an explanation of how to do so by means of Forge's Inter-Mod Communications (IMC) system.

### Overview
I attempted to make recipe additions as simple and clean as possible. Because all data transfer is done via NBT in IMC, you will need to create a single NBTTagCompound that contains all data for both the inputs and outputs for every recipe you add. When creating this tag, you need to use explicit keys when defining input/output components. All these keys will be listed below.

### Creating a Recipe Input
There are several different kinds of recipe inputs that are shared by different machines. Because I don't plan on updating this page too often, I won't list the machines that use each type of input. It's fairly intuitive which machines use which input type, however - an Enrichment Chamber will use an "ItemStackInput" input, and a Chemical Infuser will use a "ChemicalPairInput" input.  Each input contains certain components represented by keys; for example, a recipe for the Metallurgic Infuser contains keys for the ItemStack input, the type of infuse, and the amount of infuse.  Input elements like GasStacks, FluidStacks and ItemStacks will not be interpreted if they are not saved into their own individual NBTTagCompounds that have the proper key as designated below.

**ItemStackInput**:
An input containing a single ItemStack.

Keys:
* *input:* an ItemStack, saved in its own NBTTagCompound, representing the input of the recipe

**FluidInput**:
An input containing a single FluidStack.

Keys:
* *input:* a FluidStack, saved in its own NBTTagCompound, representing the input of the recipe

**GasInput**:
An input containing a single GasStack.

Keys:
* *input:* a GasStack, saved in its own NBTTagCompound, representing the input of the recipe

**AdvancedMachineInput**:
An input containing an ItemStack and a type of gas that will be consumed by the machine-defined rate.

Keys:
* *input:* an ItemStack, saved in its own NBTTagCompound, representing the input of the recipe
* *gasType:* a Gas, saved in its own NBTTagCompound, representing the type of gas used in the recipe

**ChemicalPairInput**:
An input containing a "left" GasStack and a "right" GasStack.

Keys:
* *leftInput:* a GasStack, saved in its own NBTTagCompound, representing the left input of the recipe
* *rightInput:* a GasStack, saved in its own NBTTagCompound, representing the right input of the recipe

**InfusionInput**:
An input containing an ItemStack, a type of infuse, and an amount of infuse. Used exclusively by Metallurgic Infuser.

Keys:
* *input:* an ItemStack, saved in its own NBTTagCompound, representing the input of the recipe
* *infuseType:* a String, saved in the main NBTTagCompound, representing the type of infuse used by the recipe
* *infuseAmount:* an int, saved in the main NBTTagCompound, representing the amount of infuse used by the recipe

**PressurizedInput**:
An input containing an ItemStack, a FluidStack, and a GasStack. Used exclusively by Pressurized Reaction Chamber.

Keys:
* *itemInput:* an ItemStack, saved in its own NBTTagCompound, representing the item input of the recipe
* *fluidInput:* a GasStack, saved in its own NBTTagCompound, representing the fluid input of the recipe
* *gasInput:* a FluidStack, saved in its own NBTTagCompound, representing the gas input of the recipe

### Creating a Recipe Output
Like inputs, there are several different outputs that are used by machines. An Electrolytic Separator will use a "ChemicalPairOutput" output, and a Precision Sawmill will use a "ChanceOutput." Yet again, below are the list of outputs used by machines.

**ItemStackOutput**:
An output containing a single ItemStack.

Keys:
* *output:* an ItemStack, saved in its own NBTTagCompound, representing the output of the recipe

**FluidOutput**:
An output containing a single FluidStack.

Keys:
* *output:* a FluidStack, saved in its own NBTTagCompound, representing the output of the recipe

**GasOutput**:
An output containing a single GasStack.

Keys:
* *output:* a GasStack, saved in its own NBTTagCompound, representing the output of the recipe

**ChemicalPairOutput**:
An output containing a "left" GasStack and a "right" GasStack.

Keys:
* *leftOutput:* a GasStack, saved in its own NBTTagCompound, representing the left output of the recipe
* *rightOutput:* a GasStack, saved in its own NBTTagCompound, representing the right output of the recipe

**ChanceOutput**:
An output containing a primary ItemStack, a secondary ItemStack, and a chance for the secondary ItemStack to be formed.

Keys:
* *primaryOutput:* an ItemStack, saved in its own NBTTagCompound, representing the primary output of the recipe
* *secondaryOutput:* an ItemStack, saved in its own NBTTagCompound, representing the secondary output of the recipe
* *secondaryChance:* a double, saved in the main NBTTagCompound, representing the chance of the secondary output being formed

**PressurizedOutput**:
An output containing an ItemStack and a GasStack. Used exclusively by Pressurized Reaction Chamber.

Keys:
* *itemOutput:* an ItemStack, saved in its own NBTTagCompound, representing the item output of the recipe
* *gasOutput:* a GasStack, saved in its own NBTTagCompound, representing the gas output of the recipe

### Extra Tags
Some machines require a bit of additional information in order to properly register their recipes. These exceptions, and their corresponding tags, are listed below.

**Pressurized Reaction Chamber**:

Keys:
* *extraEnergy:* a double, saved in the main NBTTagCompound, representing the amount of extra energy needed per tick when processing an ingredient
* *duration:* an int, saved in the main NBTTagCompound, representing the ticks needed to run a single operation (without upgrades)

**Electrolytic Separator**:

Keys:
* *energyUsage:* a double, saved in the main NBTTagCompound, representing the amount of energy needed to process one unit of the ingredient

### Adding the recipe
Once you have decided which input and output types you need for the recipe you intend to create, you need to find the "recipe ID" of the machine you want to add the recipe to. Usually, this is just the machine's name with no spaces or punctuation with "Recipe" appended to the end, but there are a few exceptions.

**Recipe ID exceptions:**
* *SolarEvaporationPlant*: any recipes processed by a Solar Evaporation Plant multiblock

**Example:**
Let's say we want to add a Pressurized Reaction Chamber recipe, one of the more complex recipe types. We would use the PressurizedInput input type and the PressurizedOutput output type. The recipe ID, following the naming structure defined above, would be "PressurizedReactionChamberRecipe." The resulting code would look as follows:

```java
NBTTagCompound recipeTag = new NBTTagCompound();
recipeTag.setTag("itemInput", new ItemStack(Blocks.cobblestone).writeToNBT(new NBTTagCompound());
recipeTag.setTag("fluidInput", new FluidStack(FluidRegistry.LAVA, 1000).writeToNBT(new NBTTagCompound());
recipeTag.setTag("gasInput", new GasStack(GasRegistry.getGas("oxygen"), 1000).write(new NBTTagCompound());

recipeTag.setTag("itemOutput", new ItemStack(Items.diamond).writeToNBT(new NBTTagCompound());
recipeTag.setTag("gasOutput", new GasStack(GasRegistry.getGas("hydrogen"), 1000).write(new NBTTagCompound());

//Extra tags implementation
recipeTag.setDouble("extraEnergy", 50); //Require 50 additional joules of energy per tick
recipeTag.setInteger("duration", 200); //The operation will last 200 ticks without upgrades

FMLInterModComms.sendMessage("Mekanism", "PressurizedReactionChamberRecipe", recipeTag);
```

*Note how the message is sent to mod id "Mekanism" - this is required for Mekanism to read and interpret the given recipe.*

This snippet of code will send a Pressurized Reaction Chamber Recipe to Mekanism that takes 1000 lava, 1000 oxygen and a block of cobblestone and creates 1000 hydrogen and a diamond. Of course, all the values used in this example can be changed.

### Removing a recipe (v8.1.6 or later)
Recipe removal is super easy, too.  For the recipe you want to remove, use the same process as above, but simply append "Remove" to the beginning of the message key.  For example, if I wanted to remove an Enrichment Chamber recipe, the key would be "RemoveEnrichmentChamberRecipe" (alongside with the NBT-packaged data representing the input and output).

### Removing a crafting recipe (v8.1.9 or later and before v9.4.0)
Mekanism supports interaction with its crafting recipes as well as its machine recipes.  Recipe removal is exceptionally easy on your end; simply provide the item or block you wish to disable crafting for, and Mekanism will remove all shaped and shapeless crafting recipes that are capable of crafting it.  You may consider using this functionality if you wish to disable recipes for certain Mekanism blocks or items.

The removal of a crafting recipe is very simple.  The IMC message name is "RemoveMekanismRecipes" - as mentioned previously, this will remove all crafting recipes for the item specified in the message's associated NBT data.  There are several options for specifying this item.  The first (and easiest) method involves saving an ItemStack directly to the NBT data under an embedded compound tag with the key of "itemstack".  Below is an example of this, using an ItemStack of a Mekanism machine (defined as 'machineStack', you would need to retrieve this first):

```java
NBTTagCompound itemTag = new NBTTagCompound();
itemTag.setTag("itemstack", machineStack.writeToNBT(new NBTTagCompound());
```

*Note that you can retrieve ItemStacks of Mekanism items and blocks through the handy "ItemRetriever" class in the MDK package.*

It is also possible to define an item or block simply by using its in-game name (with an optional metadata and amount value as well). Below is an example of this, referencing the Osmium Compressor ('MachineBlock', metadata value of 1):

```java
NBTTagCompound itemTag = new NBTTagCompound();
itemTag.setString("blockname", "Mekanism:MachineBlock");
itemTag.setInteger("meta", 1);
itemTag.setInteger("amount", 1); //This is unnecessary in this case, purely for example purposes
```

*If you wish to define an item, simply replace "blockname" with "itemname".*

Now that we have defined the item or block in an NBT compound, we can simply send the message to Mekanism.  Example below:

```java
FMLInterModComms.sendMessage("Mekanism", "RemoveMekanismRecipes", itemTag);
```

### Adding a crafting recipe (before v9.4.0)
Mekanism supports the use of IMC to add special shaped and shapeless Mekanism recipes to the recipe list.  Special recipes are used to transfer energy and other data between crafting inputs and results; if this doesn't apply to your item or block, simply using default Minecraft crafting should work fine.  However, if your item needs this functionality in its recipes, this tool could come in handy!

Unlike the removal of recipes, adding Mekanism recipes to the recipe list is fairly complex.  You will be required to obtain ItemStack instances of all the inputs and the output of the recipe beforehand - I suggest using my "ItemRetriever" tool in the MDK package if you need to access Mekanism items or blocks.  You also will need to specify whether or not you are adding a shaped or shapeless crafting recipe; the processes for adding each are slightly different.  If you do something wrong, I've added a good few descriptive error printouts to the parsing algorithms that you can read in the console.

**Shaped recipes:**
These can appear to be fairly complicated to add, but ultimately follow Minecraft's internal crafting structure - they're just in NBT form.  The first (and easiest) step is to write the recipe's crafting result ItemStack to an NBTTagCompound with a key of "result".  The next step is to create the recipe's input list, which is done with the use of an NBTTagList.  As this is a rather complicated process, the rest will be documented via an example.  Above the example is a vanilla registration of the corresponding recipe.

In this case we will be using dirt and iron ore to craft a diamond.  This is an unreasonable recipe for the obvious balance reasons, but also due to the fact that none of these items need to interface with Mekanism's special recipe system; this simply serves as an example.  The intended recipe input is iron ore to the left of a block of dirt on a crafting grid.

```java
//Vanilla example (Minecraft 1.7.10)
GameRegistry.addRecipe(new ItemStack(Items.diamond), new Object[] {"ID", 'I', "oreIron", 'D', Blocks.dirt});
//Note the OreDictionary reference of iron ore.

//Mekanism IMC example
NBTTagCompound recipeCompound = new NBTTagCompound(); //The master tag compound that will be sent via IMC
recipeCompound.setTag("result", new ItemStack(Items.diamond).writeToNBT(new NBTTagCompound())); //Crafting result tag, saved to the master tag

NBTTagList inputTag = new NBTTagList(); //The tag list that will contain all input data - this will be saved to the master tag

NBTTagCompound patternTag = new NBTTagCompound(); //The string representing the character representation of this recipe
patternTag.setString("pattern", "ID"); //All pattern tags must be defined with the key of "pattern"
inputTag.appendTag(patternTag);
//Note that you would add additional pattern tags to the input list if your recipe requires multiple rows of the crafting grid

NBTTagCompound ironPatternTag = new NBTTagCompound(); //The character designation of 'I'
ironPatternTag.setString("character", "I"); //Must be defined with with the key of "character"
//Saved as a string due to NBT not supporting characters (will error if the provided string has a length greater than 1)
inputTag.appendTag(ironPatternTag);
		
NBTTagCompound ironTag = new NBTTagCompound(); //The OreDictionary registration of iron ore, immediately following the character designation
ironTag.setString("oredict", "oreIron"); //Note that OreDictionary registrations must have a key of "oredict"
inputTag.appendTag(ironTag);
		
NBTTagCompound dirtPatternTag = new NBTTagCompound(); //The character designation of 'D'
dirtPatternTag.setString("character", "D"); //Again, saved as a string
inputTag.appendTag(dirtPatternTag);
		
NBTTagCompound dirtTag = new NBTTagCompound(); //An ItemStack of dirt, again immediately following the character designation
dirtTag.setTag("itemstack", new ItemStack(Blocks.dirt).writeToNBT(new NBTTagCompound())); //ItemStacks must be saved to a nested NBTTagCompound with a key of "itemstack"
inputTag.appendTag(dirtTag);
		
recipeCompound.setTag("input", inputTag); //Sets the input data to the master compound tag
FMLInterModComms.sendMessage("Mekanism", "ShapedMekanismRecipe", recipeCompound); //Sends the message to Mekanism
```

**Shapeless recipes:**
Shapeless recipes registrations are identical to that of shaped recipes, with the lack of patterns and character designations - simply send the IMC message as "ShapelessMekanismRecipe" instead of "ShapedMekanismRecipe."  Due to the similar nature of these processes, an example is not provided.

### Conclusion
Hopefully this explained in enough detail how to interact with Mekanism recipes by means of IMC messages. Please let me know if there are any issues with this page, I will update it as soon as I can if there are.

-aidancbrady