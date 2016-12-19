### `cancel( event, ui )`

_**Type**: `pinpadcancel`_

Triggered when the cancel button is clicked.

* `event`  
Type: [Event](http://api.jquery.com/Types/#Event)
* `ui`  
Type: [Object](http://api.jquery.com/Types/#Object)

_Note: The `ui` object is empty but included for consistency with other events._

**Code examples**:  
Initialize the pinpad with the `cancel` callback specified:

```javascript
$( ".selector" ).pinpad( {
    cancel: function( event, ui ) {}
} );
```

Bind an event listener to the `pinpadcancel` event:

```javascript
$( ".selector" ).on( "pinpadcancel", function( event, ui ) {} );
```


----------


### `change( event, ui )`

_**Type**: `pinpadchange`_

Triggered when the value of the pinpad changes.

* `event`  
Type: [Event](http://api.jquery.com/Types/#Event)
* `ui`  
Type: [Object](http://api.jquery.com/Types/#Object)

_Note: The `ui` object is empty but included for consistency with other events._

**Code examples**:  
Initialize the pinpad with the `change` callback specified:

```javascript
$( ".selector" ).pinpad( {
    change: function( event, ui ) {}
} );
```

Bind an event listener to the `pinpadchange` event:

```javascript
$( ".selector" ).on( "pinpadchange", function( event, ui ) {} );
```


----------


### `close( event, ui )`

_**Type**: `pinpadclose`_

Triggered when the pinpad is closed.

* `event`  
Type: [Event](http://api.jquery.com/Types/#Event)
* `ui`  
Type: [Object](http://api.jquery.com/Types/#Object)

_Note: The `ui` object is empty but included for consistency with other events._

**Code examples**:  
Initialize the pinpad with the `close` callback specified:

```javascript
$( ".selector" ).pinpad( {
    close: function( event, ui ) {}
} );
```

Bind an event listener to the `pinpadclose` event:

```javascript
$( ".selector" ).on( "pinpadclose", function( event, ui ) {} );
```


----------


### `confirm( event, ui )`

_**Type**: `pinpadconfirm`_

Triggered when the confirm button is clicked.

* `event`  
Type: [Event](http://api.jquery.com/Types/#Event)
* `ui`  
Type: [Object](http://api.jquery.com/Types/#Object)

_Note: The `ui` object is empty but included for consistency with other events._

**Code examples**:  
Initialize the pinpad with the `confirm` callback specified:

```javascript
$( ".selector" ).pinpad( {
    confirm: function( event, ui ) {}
} );
```

Bind an event listener to the `pinpadconfirm` event:

```javascript
$( ".selector" ).on( "pinpadconfirm", function( event, ui ) {} );
```


----------


### `create( event, ui )`

_**Type**: `pinpadcreate`_

Triggered when the pinpad is created.

* `event`  
Type: [Event](http://api.jquery.com/Types/#Event)
* `ui`  
Type: [Object](http://api.jquery.com/Types/#Object)
    * `options`  
    Type: [Object](http://api.jquery.com/Types/#Object)  
    The options hash of this pinpad.

**Code examples**:  
Initialize the pinpad with the `create` callback specified:

```javascript
$( ".selector" ).pinpad( {
    create: function( event, ui ) {}
} );
```

Bind an event listener to the `pinpadcreate` event:

```javascript
$( ".selector" ).on( "pinpadcreate", function( event, ui ) {} );
```


----------


### `keypress( event, ui )`

_**Type**: `pinpadkeypress`_

Triggered when the pinpad is about to insert the value of a key.

* `event`  
Type: [Event](http://api.jquery.com/Types/#Event)
* `ui`  
Type: [Object](http://api.jquery.com/Types/#Object)
    * `keyCode`  
    Type: [Number](http://api.jquery.com/Types/#Number)  
    The key code value of the pressed key.

**Code examples**:  
Initialize the pinpad with the `keypress` callback specified:

```javascript
$( ".selector" ).pinpad( {
    keypress: function( event, ui ) {}
} );
```

Bind an event listener to the `pinpadkeypress` event:

```javascript
$( ".selector" ).on( "pinpadkeypress", function( event, ui ) {} );
```


----------


### `open( event, ui )`

_**Type**: `pinpadopen`_

Triggered when the pinpad is opened.

* `event`  
Type: [Event](http://api.jquery.com/Types/#Event)
* `ui`  
Type: [Object](http://api.jquery.com/Types/#Object)

_Note: The `ui` object is empty but included for consistency with other events._

**Code examples**:  
Initialize the pinpad with the `open` callback specified:

```javascript
$( ".selector" ).pinpad( {
    open: function( event, ui ) {}
} );
```

Bind an event listener to the `pinpadopen` event:

```javascript
$( ".selector" ).on( "pinpadopen", function( event, ui ) {} );
```
