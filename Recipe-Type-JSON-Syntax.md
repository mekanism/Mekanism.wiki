## Activating
Activating recipes use the sun to "activate neutrons" inside of a gas and convert it into another gas inside of the solar neutron activator.
```json
{
  "type": "mekanism:activating",
  "input": GAS_STACK_INGREDIENT,
  "output": GAS_STACK
}
```

## Centrifuging
As of V10, the Isotopic Centrifuge is able to use a centrifugal force to separate a gas into another gas.
```json
{
  "type": "mekanism:centrifuging",
  "input": GAS_STACK_INGREDIENT,
  "output": GAS_STACK
}
```

## Chemical Dissolution
Chemical Dissolution recipes take a (per tick) gas and an item in a chemical dissolution chamber to produce a chemical output.
```json
{
  "type": "mekanism:dissolution",
  "itemInput": ITEM_STACK_INGREDIENT,
  "gasInput": GAS_STACK_INGREDIENT,
  "output": BOXED_CHEMICAL_STACK
}
```

In 1.15 the syntax was:
```json
{
  "type": "mekanism:dissolution",
  "itemInput": ITEM_STACK_INGREDIENT,
  "gasInput": GAS_STACK_INGREDIENT,
  "output": GAS_STACK
}
```

## Chemical Infusing
Chemical Infusing recipes combine two gases into another gas inside of a chemical infuser.
```json
{
  "type": "mekanism:chemical_infusing",
  "leftInput": GAS_STACK_INGREDIENT,
  "rightInput": GAS_STACK_INGREDIENT,
  "output": GAS_STACK
}
```

## Combining
Combining recipes combine multiple items into a new item. This takes place in the combiner and combining factories.
```json
{
  "type": "mekanism:combining",
  "mainInput": ITEM_STACK_INGREDIENT,
  "extraInput": ITEM_STACK_INGREDIENT,
  "output": ITEM_STACK
}
```

## Compressing
Compressing recipes compress a (per tick) gas with an item producing another item. This takes place in the osmium compressor and compressing factories.
```json
{
  "type": "mekanism:compressing",
  "itemInput": ITEM_STACK_INGREDIENT,
  "gasInput": GAS_STACK_INGREDIENT,
  "output": ITEM_STACK
}
```

## Crushing
Crushing recipes crush an item into another item. This takes place inside of the crusher and crushing factories.
```json
{
  "type": "mekanism:crushing",
  "input": ITEM_STACK_INGREDIENT,
  "output": ITEM_STACK
}
```

## Crystallizing
Crystallizing recipes crystallize a chemical into an item inside of a chemical crystallizer.
```json
{
  "type": "mekanism:crystallizing",
  "chemicalType": CHEMICAL_TYPE,
  "input": CHEMICAL_STACK_INGREDIENT,
  "output": ITEM_STACK
}
```

In 1.15 the syntax was:
```json
{
  "type": "mekanism:crystallizing",
  "input": GAS_STACK_INGREDIENT,
  "output": ITEM_STACK
}
```

## Enriching
Enriching recipes enrich items into another item inside of an enrichment chamber or enriching factories.
```json
{
  "type": "mekanism:enriching",
  "input": ITEM_STACK_INGREDIENT,
  "output": ITEM_STACK
}
```

## Evaporating
Evaporating recipes allow one fluid to evaporate into another fluid inside of a Thermal Evaporation Tower.
```json
{
  "type": "mekanism:evaporating",
  "input": FLUID_STACK_INGREDIENT,
  "output": FLUID_STACK
}
```

## Injecting
Injecting recipes inject an item with a (per tick) gas to produce another item inside of a chemical injection chamber or injecting factory.
```json
{
  "type": "mekanism:injecting",
  "itemInput": ITEM_STACK_INGREDIENT,
  "gasInput": GAS_STACK_INGREDIENT,
  "output": ITEM_STACK
}
```

## Item to Energy Conversion
Item to Energy Conversion recipes allow for converting items directly into Joules in various machines/blocks. This is the recipe type used for converting redstone into energy when placed into the energy slot.
```json
{
  "type": "mekanism:energy_conversion",
  "input": ITEM_STACK_INGREDIENT,
  "output": FLOATING_LONG
}
```

## Item to Gas Conversion
Item to Gas Conversion recipes allow for converting items directly into gases in various machines that support it.
```json
{
  "type": "mekanism:gas_conversion",
  "input": ITEM_STACK_INGREDIENT,
  "output": GAS_STACK
}
```

## Item to Infuse Type Conversion
Item to Infuse Type Conversion recipes allow for converting items directly into infuse types in metallurgic infusers and infusing factories.
```json
{
  "type": "mekanism:infusion_conversion",
  "input": ITEM_STACK_INGREDIENT,
  "output": INFUSION_STACK
}
```

## Metallurgic Infusing
Metallurgic Infusing recipes infuse an item with an infuse type to produce another item. This takes place inside the metallurgic infuser and infusing factories.
```json
{
  "type": "mekanism:metallurgic_infusing",
  "itemInput": ITEM_STACK_INGREDIENT,
  "infusionInput": INFUSION_STACK_INGREDIENT,
  "output": ITEM_STACK
}
```

## Nucleosynthesizing
As of V10, the Antiprotonic Nucleosynthesizer can use a (per tick) gas and mass amounts of energy to convert items into other items.

`duration` is the duration in ticks it takes the recipe to complete. Must be greater than zero

```json
{
  "type": "mekanism:nucleosynthesizing",
  "itemInput": ITEM_STACK_INGREDIENT,
  "gasInput": GAS_STACK_INGREDIENT,
  "output": ITEM_STACK,
  "duration": int
}
```

## Oxidizing
Oxidizing recipes oxidize items into gases inside of a chemical oxidizer.
```json
{
  "type": "mekanism:oxidizing",
  "input": ITEM_STACK_INGREDIENT,
  "output": GAS_STACK
}
```

## Painting
As of V10.1, Painting recipes allow painting items with a given pigment inside of a painting machine to change them into another item.
```json
{
  "type": "mekanism:painting",
  "itemInput": ITEM_STACK_INGREDIENT,
  "chemicalInput": PIGMENT_STACK_INGREDIENT,
  "output": ITEM_STACK
}
```

## Pigment Extracting
As of V10.1, Pigment Extracting recipes allow extracting a pigment from an item inside of a pigment extractor.
```json
{
  "type": "mekanism:pigment_extracting",
  "input": ITEM_STACK_INGREDIENT,
  "output": PIGMENT_STACK
}
```

## Pigment Mixing
As of V10.1, Pigment Mixing recipes combine two pigments into another pigment inside of a pigment mixer.
```json
{
  "type": "mekanism:pigment_mixing",
  "leftInput": PIGMENT_STACK_INGREDIENT,
  "rightInput": PIGMENT_STACK_INGREDIENT,
  "output": PIGMENT_STACK
}
```

## Purifying
Purifying recipes purify an item with a (per tick) gas to produce another item inside of the purification chamber and purifying factories.
```json
{
  "type": "mekanism:purifying",
  "itemInput": ITEM_STACK_INGREDIENT,
  "gasInput": GAS_STACK_INGREDIENT,
  "output": ITEM_STACK
}
```

## Reaction
Reaction recipes combine an item, gas, and fluid into an item and gas. At least one output either `itemOutput` or `gasOutput` is required. If you only want the recipe to have one output type, you should just omit the line for the type you do not want.

`energyRequired` is an optional key that specifies how much "extra" energy this recipe requires. Defaults to zero

`duration` is the duration in ticks it takes the recipe to complete. Must be greater than zero

```json
{
  "type": "mekanism:reaction",
  "itemInput": ITEM_STACK_INGREDIENT,
  "fluidInput": FLUID_STACK_INGREDIENT,
  "gasInput": GAS_STACK_INGREDIENT,
  "energyRequired": FLOATING_LONG,
  "duration": int,
  "itemOutput": ITEM_STACK,
  "gasOutput": GAS_STACK
}
```

## Rotary
Rotary recipes are used to convert gases to fluids and fluids to gases inside of a rotary condensentrator. At least one conversion direction is required: `fluidInput` to `gasOutput` or `gasInput` to `fluidOutput`. Most Mekanism rotary condensentrator recipes have both directions included but properly support recipes that go in only one direction.
```json
{
  "type": "mekanism:rotary",
  "fluidInput": FLUID_STACK_INGREDIENT,
  "gasOutput": GAS_STACK,
  "gasInput": GAS_STACK_INGREDIENT,
  "fluidOutput": FLUID_STACK
}
```

## Sawing
Sawing recipes allow for sawing an item into components of the item using a sawing factory. At least one output is required. This can be either `mainOutput` or `secondaryOutput` AND `secondaryChance`.

`secondaryChance` must be a number greater than zero and at most one.

```json
{
  "type": "mekanism:sawing",
  "input": ITEM_STACK_INGREDIENT,
  "mainOutput": ITEM_STACK,
  "secondaryOutput": ITEM_STACK,
  "secondaryChance": double
}
```

## Separating
Separating recipes separate a fluid into two gases. This takes place in the electrolytic separator.

`energyMultiplier` is an optional key that is multiplied by the configured hydrogen separating energy cost. This value defaults to one, and must be greater than or equal to one.

```json
{
  "type": "mekanism:separating",
  "input": FLUID_STACK_INGREDIENT,
  "energyMultiplier": FLOATING_LONG,
  "leftGasOutput": GAS_STACK,
  "rightGasOutput": GAS_STACK
}
```

## Smelting
Mekanim's Energized Smelter is able to look at the normal smelting recipe list as well as this secondary list (for cases where you may want stacked inputs or just not want the vanilla furnace to be able to smelt it)
```json
{
  "type": "mekanism:smelting",
  "input": ITEM_STACK_INGREDIENT,
  "output": ITEM_STACK
}
```

## Washing
Washing recipes wash a "dirty" slurry with a fluid to produce a "clean" slurry inside of the chemical washer.
```json
{
  "type": "mekanism:washing",
  "fluidInput": FLUID_STACK_INGREDIENT,
  "slurryInput": SLURRY_STACK_INGREDIENT,
  "output": SLURRY_STACK
}
```

In 1.15 the syntax was:
```json
{
  "type": "mekanism:washing",
  "fluidInput": FLUID_STACK_INGREDIENT,
  "gasInput": GAS_STACK_INGREDIENT,
  "output": GAS_STACK
}
```