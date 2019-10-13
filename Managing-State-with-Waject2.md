# What is a Waject?
`waject()` is a JavaScript library for managing state. The version used on *Blood and Sand* is upgraded to be more modern by utilizing **Proxy**, and is not documented anywhere but here as of this writing.

## `waject(`*`Object`*`target) ->`*`Proxy`*
`waject` is an extendable function that converts a target object into a proxy that may be used to listen for changes on `get` or `set` occurrences.

### Example:
```
// Create a waject
let example = waject({
    message: "hello, world"
});

// Listen for "set" change on "message"
example.on("set", "message", (target, property, value) => {
    console.log(property, "changed to", value);
});

// Change "message", triggering a "set" occurrence
example.message = "Goodnight";
// console logs "message changed to Goodnight"

console.log(example.message); // "Goodnight"
```
