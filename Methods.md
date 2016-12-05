### `cancel()`

_**Returns: [jQuery](http://api.jquery.com/Types/#jQuery) ([plugin only](http://learn.jquery.com/jquery-ui/widget-factory/widget-method-invocation/))**_

Triggers a click on the cancel command button.

* This method does not accept any arguments.

***

### `clear()`

_**Returns: [jQuery](http://api.jquery.com/Types/#jQuery) ([plugin only](http://learn.jquery.com/jquery-ui/widget-factory/widget-method-invocation/))**_

Clears the content of the pinpad input value.

* This method does not accept any arguments.

***

### `confirm()`

_**Returns: [jQuery](http://api.jquery.com/Types/#jQuery) ([plugin only](http://learn.jquery.com/jquery-ui/widget-factory/widget-method-invocation/))**_

Triggers a click on the confirm command button.

* This method does not accept any arguments.

***

### `destroy()`

_**Returns: [jQuery](http://api.jquery.com/Types/#jQuery) ([plugin only](http://learn.jquery.com/jquery-ui/widget-factory/widget-method-invocation/))**_

Removes the pinpad functionality completely. This will return the element back to its pre-init state.

* This method does not accept any arguments.

***

### `disable()`

_**Returns: [jQuery](http://api.jquery.com/Types/#jQuery) ([plugin only](http://learn.jquery.com/jquery-ui/widget-factory/widget-method-invocation/))**_

Disables the pinpad.

* This method does not accept any arguments.

***

### `enable()`

_**Returns: [jQuery](http://api.jquery.com/Types/#jQuery) ([plugin only](http://learn.jquery.com/jquery-ui/widget-factory/widget-method-invocation/))**_

Enables the pinpad.

* This method does not accept any arguments.

***

### `instance()`

_**Returns: [Object](http://api.jquery.com/Types/#Object)**_

Retrieves the pinpad's instance object. If the element does not have an associated instance, `undefined` is returned.

Unlike other widget methods, `instance()` is safe to call on any element after the pinpad plugin has loaded.

* This method does not accept any arguments.

***

### `option( optionName )`

_**Returns: [Object](http://api.jquery.com/Types/#Object)**_

Gets the value currently associated with the specified `optionName`.

**Note:** For options that have objects as their value, you can get the value of a specific key by using dot notation. For example, `"foo.bar"` would get the value of the `bar` property on the `foo` option.

* `optionName`  
Type: [String](http://api.jquery.com/Types/#String)  
The name of the option to get.

***

### `option()`

_**Returns: [PlainObject](http://api.jquery.com/Types/#PlainObject)**_

Gets an object containing key/value pairs representing the current pinpad options hash.

* This method does not accept any arguments.

***

### `option( optionName, value )`

_**Returns: [jQuery](http://api.jquery.com/Types/#jQuery) ([plugin only](http://learn.jquery.com/jquery-ui/widget-factory/widget-method-invocation/))**_

Sets the value of the pinpad option associated with the specified `optionName`.

**Note:** For options that have objects as their value, you can set the value of just one property by using dot notation for `optionName`. For example, `"foo.bar"` would update only the `bar` property of the `foo` option.

* `optionName`  
Type: [String](http://api.jquery.com/Types/#String)  
The name of the option to set.
* `value`  
Type: [Object](http://api.jquery.com/Types/#Object)  
A value to set for the option.

***

### `option( options )`

Sets one or more options for the pinpad.

* `options`  
Type: [Object](http://api.jquery.com/Types/#Object)  
A map of option-value pairs to set.

***

### `output()`

_**Returns: [jQuery](http://api.jquery.com/Types/#jQuery)**_

Returns a `jQuery` object containing the output element of the pinpad. The output element is used to display the pinpad input value for human, while the pinpad input element is used for computing like data validation or data transmission.

* This method does not accept any arguments.

***

### `refresh()`

_**Returns: [jQuery](http://api.jquery.com/Types/#jQuery) ([plugin only](http://learn.jquery.com/jquery-ui/widget-factory/widget-method-invocation/))**_

Renderizes the pinpad with its actual state.

* This method does not accept any arguments.

***

### `value()`

_**Returns: [String](http://api.jquery.com/Types/#String)**_

Gets the current value of the pinpad.

* This method does not accept any arguments.

***

### `value( value )`

_**Returns: [jQuery](http://api.jquery.com/Types/#jQuery) ([plugin only](http://learn.jquery.com/jquery-ui/widget-factory/widget-method-invocation/))**_

Sets the current value of the pinpad.

* `value`  
Type: [String](http://api.jquery.com/Types/#String)  
The value to set.

***

### `widget()`

_**Returns: [jQuery](http://api.jquery.com/Types/#jQuery)**_

Returns a `jQuery` object containing the element visually representing the pinpad.

* This method does not accept any arguments.

