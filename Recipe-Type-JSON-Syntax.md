## Chemical Dissolution

Chemical Dissolution recipes take a gas and an item in a chemical dissolution chamber to produce a gas output.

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

Compressing recipes compress a gas with an item producing another item. This takes place in the osmium compressor and compressing factories.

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

Crystallizing recipes crystallize a gas into an item inside of a chemical crystallizer.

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

## Injecting

Injecting recipes inject an item with a gas to produce another item inside of a chemical injection chamber or injecting factory.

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
```json
{
  "type": "mekanism:metallurgic_infusing",
  "itemInput": ITEM_STACK_INGREDIENT,
  "infusionInput": INFUSION_STACK_INGREDIENT,
  "output": ITEM_STACK
}
```

## Oxidizing
```json
{
  "type": "mekanism:oxidizing",
  "input": ITEM_STACK_INGREDIENT,
  "output": GAS_STACK
}
```

## Pressurized Reaction Chamber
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

`energyRequired` is an optional key that specifies how much "extra" energy this recipe requires. Defaults to zero
`duration` is the duration in ticks it takes the recipe to complete. Must be greater than zero
At least one output either `itemOutput` or `gasOutput` is required. If you only want the recipe to have one output type, you should just omit the line for the type you do not want.

## Purification Chamber
```json
{
  "type": "mekanism:purifying",
  "itemInput": ITEM_STACK_INGREDIENT,
  "gasInput": GAS_STACK_INGREDIENT,
  "output": ITEM_STACK
}
```

## Rotary Condensentrator
```json
{
  "type": "mekanism:rotary",
  "fluidInput": FLUID_STACK_INGREDIENT,
  "gasOutput": GAS_STACK,
  "gasInput": GAS_STACK_INGREDIENT,
  "fluidOutput": FLUID_STACK
}
```

At least one conversion direction is required: `fluidInput` to `gasOutput` or `gasInput` to `fluidOutput`. Most Mekanism rotary condensentrator recipes have both directions included but properly support recipes that go in only one direction.


## Sawing
```json
{
  "type": "mekanism:sawing",
  "input": ITEM_STACK_INGREDIENT,
  "mainOutput": ITEM_STACK,
  "secondaryOutput": ITEM_STACK,
  "secondaryChance": double
}
```

At least one output is required. This can be either `mainOutput` or `secondaryOutput` AND `secondaryChance`.
`secondaryChance` must be a number greater than zero and at most one.

## Separating

Separating recipes separate a fluid into two gases. This takes place in the electrolytic separator.

```json
{
  "type": "mekanism:separating",
  "input": FLUID_STACK_INGREDIENT,
  "energyMultiplier": FLOATING_LONG,
  "leftGasOutput": GAS_STACK,
  "rightGasOutput": GAS_STACK
}
```

`energyMultiplier` is an optional key that is multiplied by the configured hydrogen separating energy cost. This value defaults to one, and must be greater than or equal to one.

## Smelting

Mekanim's Energized Smelter is able to look at the normal smelting recipe list as well as this secondary list (for cases where you may want stacked inputs or just not want the vanilla furnace to be able to smelt it)

```json
{
  "type": "mekanism:smelting",
  "input": ITEM_STACK_INGREDIENT,
  "output": ITEM_STACK
}
```

## Solar Neutron Activator
```json
{
  "type": "mekanism:activating",
  "input": GAS_STACK_INGREDIENT,
  "output": GAS_STACK
}
```

## Thermal Evaporation Tower
```json
{
  "type": "mekanism:evaporating",
  "input": FLUID_STACK_INGREDIENT,
  "output": FLUID_STACK
}
```

## Washing

Washing recipes wash a gas with a fluid to produce a "clean" gas inside of the chemical washer.

```json
{
  "type": "mekanism:washing",
  "fluidInput": FLUID_STACK_INGREDIENT,
  "gasInput": GAS_STACK_INGREDIENT,
  "output": GAS_STACK
}
```