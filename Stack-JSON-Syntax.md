## Item Stack

`count` is an optional key for specifying the size of the stack, defaults to one, must be at least one.

`nbt` is an optional key for specifying any NBT the Item Stack has.

```json
{
  "item": REGISTRY_NAME,
  "count": int,
  "nbt": string
}
```

## Fluid Stack

`nbt` is an optional key for specifying any NBT the Fluid Stack has.

```json
{
  "fluid": REGISTRY_NAME,
  "amount": int,
  "nbt": string
}
```

## Gas Stack
```json
{
  "gas": REGISTRY_NAME,
  "amount": long
}
```

## Infusion Stack
```json
{
  "infuse_type": REGISTRY_NAME,
  "amount": long
}
```

## Slurry Stack
```json
{
  "slurry": REGISTRY_NAME,
  "amount": long
}
```

## Pigment Stack

Currently Pigment's are not added by anything in Mekanism, but we mention them here anyways.

```json
{
  "pigment": REGISTRY_NAME,
  "amount": long
}
```

## Boxed Chemical Stack

Boxed chemical stacks follow the same format as any of the chemical stacks (gas, infusion, slurry, or pigment) but they have an extra helper tag called to `chemicalType` inside the block to specify the type of chemical being deserialized. Eventually this might be changed to be automatic. The valid chemical types are:

- gas
- infuse_type
- slurry
- pigment

For example a Boxed Gas Stack would look like:
```json
{
  "gas": REGISTRY_NAME,
  "amount": long,
  "chemicalType": "gas"
}
```