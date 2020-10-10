This is part of the Javascript Api documentation.

# `Store`
#### Provides functions for writing to a config file
<br>

***

### `Store.create(filename, defaults = {})`
_Gets an existing store or creates a new one using the provided defaults, returns a new store instance_

<br>
<br>
<br>
<br>
<br>

# `Store Instances`
#### Provides functions for writing to a config file
<br>

***

### `instance.get(key)`
_Gets a value from the store_

### `instance.getOrDefault(key, defaultValue)`
_Gets a value from the store, or a specified default if the value is not present_

### `instance.set(key, value)`
_Sets a value in the store, returning the previous value. __Automatically saves.___

### `instance.getName()`
_Returns the name of the store_

### `instance.has(key)`
_Detects if a store has a value, returns `true` or `false`_

### `instance.save()`
_Saves the store_

### `instance.toString()`
_Returns the raw content in string form_
