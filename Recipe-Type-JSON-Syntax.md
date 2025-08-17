## Activating
Activating recipes use the sun to "activate neutrons" inside of a chemical and convert it into another chemical inside of the solar neutron activator.
```json
{
  "type": "mekanism:activating",
  "input": CHEMICAL_STACK_INGREDIENT,
  "output": CHEMICAL_STACK
}
```

<details>
  <summary>1.15-1.20.1 syntax</summary>

  ```json
  {
    "type": "mekanism:activating",
    "input": GAS_STACK_INGREDIENT,
    "output": GAS_STACK
  }
  ```
</details>

## Centrifuging
The Isotopic Centrifuge is able to use a centrifugal force to separate a chemical into another chemical.
```json
{
  "type": "mekanism:centrifuging",
  "input": CHEMICAL_STACK_INGREDIENT,
  "output": CHEMICAL_STACK
}
```

<details>
  <summary>1.16-1.20.1 syntax</summary>

  ```json
  {
    "type": "mekanism:centrifuging",
    "input": GAS_STACK_INGREDIENT,
    "output": GAS_STACK
  }
  ```
</details>

## Chemical Dissolution
Chemical Dissolution recipes take a chemical and an item in a chemical dissolution chamber to produce a chemical output.

`per_tick_usage` is a boolean (either `true` or `false`) that determines if the chemical is used each tick, or just once at the end when the recipe completes. This used to default to true for chemical dissolution recipes.

```json
{
  "type": "mekanism:dissolution",
  "item_input": ITEM_STACK_INGREDIENT,
  "chemical_input": CHEMICAL_STACK_INGREDIENT,
  "output": CHEMICAL_STACK,
  "per_tick_usage": boolean
}
```

<details>
  <summary>1.16-1.20.1 syntax</summary>

  ```json
  {
    "type": "mekanism:dissolution",
    "itemInput": ITEM_STACK_INGREDIENT,
    "gasInput": GAS_STACK_INGREDIENT,
    "output": BOXED_CHEMICAL_STACK
  }
  ```
</details>

<details>
  <summary>1.15 syntax</summary>

  ```json
  {
    "type": "mekanism:dissolution",
    "itemInput": ITEM_STACK_INGREDIENT,
    "gasInput": GAS_STACK_INGREDIENT,
    "output": GAS_STACK
  }
  ```
</details>

## Chemical Infusing
Chemical Infusing recipes combine two chemicals into another chemical inside of a chemical infuser.
```json
{
  "type": "mekanism:chemical_infusing",
  "left_input": CHEMICAL_STACK_INGREDIENT,
  "right_input": CHEMICAL_STACK_INGREDIENT,
  "output": CHEMICAL_STACK
}
```

<details>
  <summary>1.15-1.20.1 syntax</summary>

  ```json
  {
    "type": "mekanism:chemical_infusing",
    "leftInput": GAS_STACK_INGREDIENT,
    "rightInput": GAS_STACK_INGREDIENT,
    "output": GAS_STACK
  }
  ```
</details>

## Combining
Combining recipes combine multiple items into a new item. This takes place in the combiner and combining factories.
```json
{
  "type": "mekanism:combining",
  "main_input": ITEM_STACK_INGREDIENT,
  "extra_input": ITEM_STACK_INGREDIENT,
  "output": ITEM_STACK
}
```

<details>
  <summary>1.15-1.20.1 syntax</summary>

  ```json
  {
    "type": "mekanism:combining",
    "mainInput": ITEM_STACK_INGREDIENT,
    "extraInput": ITEM_STACK_INGREDIENT,
    "output": ITEM_STACK
  }
  ```
</details>

## Compressing
Compressing recipes compress a chemical with an item producing another item. This takes place in the osmium compressor and compressing factories.

`per_tick_usage` is a boolean (either `true` or `false`) that determines if the chemical is used each tick, or just once at the end when the recipe completes. This used to default to true for compressing recipes.

```json
{
  "type": "mekanism:compressing",
  "item_input": ITEM_STACK_INGREDIENT,
  "chemical_input": CHEMICAL_STACK_INGREDIENT,
  "output": ITEM_STACK,
  "per_tick_usage": boolean
}
```

<details>
  <summary>1.15-1.20.1 syntax</summary>

  ```json
  {
    "type": "mekanism:compressing",
    "itemInput": ITEM_STACK_INGREDIENT,
    "gasInput": GAS_STACK_INGREDIENT,
    "output": ITEM_STACK
  }
  ```
</details>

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
  "input": CHEMICAL_STACK_INGREDIENT,
  "output": ITEM_STACK
}
```

<details>
  <summary>1.16-1.20.1 syntax</summary>

  ```json
  {
    "type": "mekanism:crystallizing",
    "chemicalType": CHEMICAL_TYPE,
    "input": CHEMICAL_STACK_INGREDIENT,
    "output": ITEM_STACK
  }
  ```
</details>

<details>
  <summary>1.15 syntax</summary>

  ```json
  {
    "type": "mekanism:crystallizing",
    "input": GAS_STACK_INGREDIENT,
    "output": ITEM_STACK
  }
  ```
</details>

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
Injecting recipes inject an item with a chemical to produce another item inside of a chemical injection chamber or injecting factory.

`per_tick_usage` is a boolean (either `true` or `false`) that determines if the chemical is used each tick, or just once at the end when the recipe completes. This used to default to true for injecting recipes.

```json
{
  "type": "mekanism:injecting",
  "item_input": ITEM_STACK_INGREDIENT,
  "chemical_input": CHEMICAL_STACK_INGREDIENT,
  "output": ITEM_STACK,
  "per_tick_usage": boolean
}
```

<details>
  <summary>1.15-1.20.1 syntax</summary>

  ```json
  {
    "type": "mekanism:injecting",
    "itemInput": ITEM_STACK_INGREDIENT,
    "gasInput": GAS_STACK_INGREDIENT,
    "output": ITEM_STACK
  }
  ```
</details>

## Item to Energy Conversion
Item to Energy Conversion recipes allow for converting items directly into Joules in various machines/blocks. This is the recipe type used for converting redstone into energy when placed into the energy slot.

`output` is the amount of energy produced in Joules. Must be greater than zero

```json
{
  "type": "mekanism:energy_conversion",
  "input": ITEM_STACK_INGREDIENT,
  "output": long
}
```

<details>
  <summary>1.15-1.20.1 syntax</summary>

  ```json
  {
    "type": "mekanism:energy_conversion",
    "input": ITEM_STACK_INGREDIENT,
    "output": FLOATING_LONG
  }
  ```
</details>

## Item to Chemical Conversion
Item to Chemical Conversion recipes allow for converting items directly into chemicals in various machines that support it.
```json
{
  "type": "mekanism:chemical_conversion",
  "input": ITEM_STACK_INGREDIENT,
  "output": CHEMICAL_STACK
}
```

## Metallurgic Infusing
Metallurgic Infusing recipes infuse an item with a chemical to produce another item. This takes place inside the metallurgic infuser and infusing factories.

`per_tick_usage` is a boolean (either `true` or `false`) that determines if the chemical is used each tick, or just once at the end when the recipe completes. This used to default to false for metallurgic infusing recipes.

```json
{
  "type": "mekanism:metallurgic_infusing",
  "item_input": ITEM_STACK_INGREDIENT,
  "chemical_input": CHEMICAL_STACK_INGREDIENT,
  "output": ITEM_STACK,
  "per_tick_usage": boolean
}
```

<details>
  <summary>1.15-1.20.1 syntax</summary>

  ```json
  {
    "type": "mekanism:metallurgic_infusing",
    "itemInput": ITEM_STACK_INGREDIENT,
    "infusionInput": INFUSION_STACK_INGREDIENT,
    "output": ITEM_STACK
  }
  ```
</details>

## Nucleosynthesizing
The Antiprotonic Nucleosynthesizer can use a chemical and mass amounts of energy to convert items into other items.

`duration` is the duration in ticks it takes the recipe to complete. Must be greater than zero

`per_tick_usage` is a boolean (either `true` or `false`) that determines if the chemical is used each tick, or just once at the end when the recipe completes. This used to default to true for nucleosynthesizing recipes.

```json
{
  "type": "mekanism:nucleosynthesizing",
  "item_input": ITEM_STACK_INGREDIENT,
  "chemical_input": CHEMICAL_STACK_INGREDIENT,
  "output": ITEM_STACK,
  "duration": int,
  "per_tick_usage": boolean
}
```

<details>
  <summary>1.16-1.20.1 syntax</summary>

  ```json
  {
    "type": "mekanism:nucleosynthesizing",
    "itemInput": ITEM_STACK_INGREDIENT,
    "gasInput": GAS_STACK_INGREDIENT,
    "output": ITEM_STACK,
    "duration": int
  }
  ```
</details>

## Oxidizing
Oxidizing recipes oxidize items into chemicals inside of a chemical oxidizer.
```json
{
  "type": "mekanism:oxidizing",
  "input": ITEM_STACK_INGREDIENT,
  "output": CHEMICAL_STACK
}
```

<details>
  <summary>1.15-1.20.1 syntax</summary>

  ```json
  {
    "type": "mekanism:oxidizing",
    "input": ITEM_STACK_INGREDIENT,
    "output": GAS_STACK
  }
  ```
</details>

## Painting
Painting recipes allow painting items with a given chemical inside of a painting machine to change them into another item.

`per_tick_usage` is a boolean (either `true` or `false`) that determines if the chemical is used each tick, or just once at the end when the recipe completes. This used to default to false for painting recipes.

```json
{
  "type": "mekanism:painting",
  "item_input": ITEM_STACK_INGREDIENT,
  "chemical_input": CHEMICAL_STACK_INGREDIENT,
  "output": ITEM_STACK,
  "per_tick_usage": boolean
}
```

<details>
  <summary>1.16.5-1.20.1 syntax</summary>

  Initially added in Mekanism V10.1

  ```json
  {
    "type": "mekanism:painting",
    "itemInput": ITEM_STACK_INGREDIENT,
    "chemicalInput": PIGMENT_STACK_INGREDIENT,
    "output": ITEM_STACK
  }
  ```
</details>

## Pigment Extracting
Pigment Extracting recipes allow extracting a chemicalfrom an item inside of a pigment extractor.
```json
{
  "type": "mekanism:pigment_extracting",
  "input": ITEM_STACK_INGREDIENT,
  "output": CHEMICAL_STACK
}
```

<details>
  <summary>1.16.5-1.20.1 syntax</summary>

  Initially added in Mekanism V10.1

  ```json
  {
    "type": "mekanism:pigment_extracting",
    "input": ITEM_STACK_INGREDIENT,
    "output": PIGMENT_STACK
  }
  ```
</details>

## Pigment Mixing
Pigment Mixing recipes combine two chemicals into another chemical inside of a pigment mixer.
```json
{
  "type": "mekanism:pigment_mixing",
  "left_input": CHEMICAL_STACK_INGREDIENT,
  "right_input": CHEMICAL_STACK_INGREDIENT,
  "output": CHEMICAL_STACK
}
```

<details>
  <summary>1.16.5-1.20.1 syntax</summary>

  Initially added in Mekanism V10.1

  ```json
  {
    "type": "mekanism:pigment_mixing",
    "leftInput": PIGMENT_STACK_INGREDIENT,
    "rightInput": PIGMENT_STACK_INGREDIENT,
    "output": PIGMENT_STACK
  }
  ```
</details>

## Purifying
Purifying recipes purify an item with a chemical to produce another item inside of the purification chamber and purifying factories.

`per_tick_usage` is a boolean (either `true` or `false`) that determines if the chemical is used each tick, or just once at the end when the recipe completes. This used to default to true for purifying recipes.

```json
{
  "type": "mekanism:purifying",
  "item_input": ITEM_STACK_INGREDIENT,
  "chemical_input": CHEMICAL_STACK_INGREDIENT,
  "output": ITEM_STACK,
  "per_tick_usage": boolean
}
```

<details>
  <summary>1.15-1.20.1 syntax</summary>

  ```json
  {
    "type": "mekanism:purifying",
    "itemInput": ITEM_STACK_INGREDIENT,
    "gasInput": GAS_STACK_INGREDIENT,
    "output": ITEM_STACK
  }
  ```
</details>

## Reaction
Reaction recipes combine an item, chemical, and fluid into an item and chemical. At least one output either `item_output` or `chemical_output` is required. If you only want the recipe to have one output type, you should just omit the line for the type you do not want.

`energy_required` is an optional key that specifies how much "extra" energy this recipe requires. Defaults to zero. Must be non-negative

`duration` is the duration in ticks it takes the recipe to complete. Must be greater than zero

```json
{
  "type": "mekanism:reaction",
  "item_input": ITEM_STACK_INGREDIENT,
  "fluid_input": FLUID_STACK_INGREDIENT,
  "chemical_input": CHEMICAL_STACK_INGREDIENT,
  "energy_required": long,
  "duration": int,
  "item_output": ITEM_STACK,
  "chemical_output": CHEMICAL_STACK
}
```

<details>
  <summary>1.15-1.20.1 syntax</summary>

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
</details>

## Rotary
Rotary recipes are used to convert chemicals to fluids and fluids to chemicals inside of a rotary condensentrator. At least one conversion direction is required: `fluid_input` to `chemical_output` or `chemical_input` to `fluid_output`. Most Mekanism rotary condensentrator recipes have both directions included but properly support recipes that go in only one direction.
```json
{
  "type": "mekanism:rotary",
  "fluid_input": FLUID_STACK_INGREDIENT,
  "chemical_output": CHEMICAL_STACK,
  "chemical_input": CHEMICAL_STACK_INGREDIENT,
  "fluid_output": FLUID_STACK
}
```

<details>
  <summary>1.15-1.20.1 syntax</summary>

  ```json
  {
    "type": "mekanism:rotary",
    "fluidInput": FLUID_STACK_INGREDIENT,
    "gasOutput": GAS_STACK,
    "gasInput": GAS_STACK_INGREDIENT,
    "fluidOutput": FLUID_STACK
  }
  ```
</details>

## Sawing
Sawing recipes allow for sawing an item into components of the item using a sawing factory. At least one output is required. This can be either `main_output` or `secondary_output` AND `secondary_chance`.

`secondary_chance` must be a number greater than zero and at most one.

```json
{
  "type": "mekanism:sawing",
  "input": ITEM_STACK_INGREDIENT,
  "main_output": ITEM_STACK,
  "secondary_output": ITEM_STACK,
  "secondary_chance": double
}
```

<details>
  <summary>1.15-1.20.1 syntax</summary>

  ```json
  {
    "type": "mekanism:sawing",
    "input": ITEM_STACK_INGREDIENT,
    "mainOutput": ITEM_STACK,
    "secondaryOutput": ITEM_STACK,
    "secondaryChance": double
  }
  ```
</details>

## Separating
Separating recipes separate a fluid into two chemicals. This takes place in the electrolytic separator.

`energy_multiplier` is an optional key that is multiplied by the configured hydrogen separating energy cost. This value defaults to one, and must be greater than or equal to one.

```json
{
  "type": "mekanism:separating",
  "input": FLUID_STACK_INGREDIENT,
  "energy_multiplier": long,
  "left_chemical_output": CHEMICAL_STACK,
  "right_chemical_output": CHEMICAL_STACK
}
```

<details>
  <summary>1.15-1.20.1 syntax</summary>

  ```json
  {
    "type": "mekanism:separating",
    "input": FLUID_STACK_INGREDIENT,
    "energyMultiplier": FLOATING_LONG,
    "leftGasOutput": GAS_STACK,
    "rightGasOutput": GAS_STACK
  }
  ```
</details>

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
  "fluid_input": FLUID_STACK_INGREDIENT,
  "chemical_input": CHEMICAL_STACK_INGREDIENT,
  "output": CHEMICAL_STACK
}
```

<details>
  <summary>1.15-1.20.1 syntax</summary>

  ```json
  {
    "type": "mekanism:washing",
    "fluidInput": FLUID_STACK_INGREDIENT,
    "slurryInput": SLURRY_STACK_INGREDIENT,
    "output": SLURRY_STACK
  }
  ```
</details>

<details>
  <summary>1.15 syntax</summary>

  ```json
  {
    "type": "mekanism:washing",
    "fluidInput": FLUID_STACK_INGREDIENT,
    "gasInput": GAS_STACK_INGREDIENT,
    "output": GAS_STACK
  }
  ```
</details>

## Item to Gas Conversion (Pre 10.7.0 only)
Item to Gas Conversion recipes allow for converting items directly into gases in various machines that support it.
```json
{
  "type": "mekanism:gas_conversion",
  "input": ITEM_STACK_INGREDIENT,
  "output": GAS_STACK
}
```

## Item to Infuse Type Conversion (Pre 10.7.0 only)
Item to Infuse Type Conversion recipes allow for converting items directly into infuse types in metallurgic infusers and infusing factories.
```json
{
  "type": "mekanism:infusion_conversion",
  "input": ITEM_STACK_INGREDIENT,
  "output": INFUSION_STACK
}
```