# jQuery UI Pinpad Widget

Display an interactive PIN pad.

## What is the jQuery UI Pinpad?

The jQuery UI Pinpad is a widget which can be used display a virtual pin pad on a web page. The pinpad widget must be tied to an `input:text` or an `input:password` element.

Only numeric keys and the decimal point of the numeric pad can be used on a pinpad input.

## Theming

The pinpad widget uses the [jQuery UI CSS framework](http://api.jqueryui.com/theming/css-framework/) to style its look and feel. If pinpad specific styling is needed, the following CSS class names can be used for overrides or as keys for the `classes` option:

* `ui-pinpad`: The outer container of the pinpad.
    * `ui-pinpad-num-pad`: The numeric pad container.
        * `ui-pinpad-key`: Numeric pad key buttons.
        * `ui-pinpad-key-dec`: The decimal point key button.
        * `ui-pinpad-key-empty`: Empty key buttons.
        * `ui-pinpad-key-num-pad-[0-9]`: Digit key buttons 0 to 9.
    * `ui-pinpad-command-panel`: The command panel container.
        * `ui-pinpad-command`: Command buttons.
        * `ui-pinpad-command-cancel`: Cancel command button.
        * `ui-pinpad-command-correct`: Correct command button.
        * `ui-pinpad-command-confirm`: Confirm command button.
        * `ui-pinpad-command-{name}`: Custom command button. The `{name}` identifies the command button.
* `ui-pinpad-input`: The input element that pinpad widget was instantiated with.
* `ui-pinpad-output`: The input element where the pinpad input value is displayed.
