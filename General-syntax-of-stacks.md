### Item Stack
```json
{
  "item": REGISTRY_NAME,
  "count": int,
  "nbt": string
}
```

`count` is an optional key for specifying the size of the stack, defaults to one, must be at least one.
`nbt` is an optional key for specifying any NBT the Item Stack has.

### Fluid Stack
```json
{
  "fluid": REGISTRY_NAME,
  "amount": int,
  "nbt": string
}
```

`nbt` is an optional key for specifying any NBT the Fluid Stack has.


### Gas Stack
```json
{
  "gas": REGISTRY_NAME,
  "amount": long
}
```

### Infusion Stack
```json
{
  "infuse_type": REGISTRY_NAME,
  "amount": long
}
```