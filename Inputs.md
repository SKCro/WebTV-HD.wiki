Due to the way the theme works, you'll have to add some inputs in a specific way. All inputs must have the ``input`` class so the selection box doesn't turn green when selecting them.

## Text inputs

These can generally be added in as normal via an `<input type=text>` tag. Password fields and other text-based fields should work the same.

Example:

`<input type="text" name="textboxName" id="textboxID" placeholder="Placeholder" class="input">`

## Buttons

Currently, you have to use `<input type="submit">` or `<input type="button">` to add a WebTV-style button to the page. This will change in the future, but you'll have to do that for right now.
I plan to use a more standard `<button>` modification with different classes for each button type.

Example:

`<input type="submit" value="Label" class="input">`

or

`<input type="button" value="Label" class="input">`

If you want the selection box to highlight your button in green when clicked (like other page elements), remove the input class.

## Checkboxes

These can generally be added in as normal via an `<input type="checkbox">` tag.

Example:

`<input type="checkbox" class="input">`

## Radio buttons

These can generally be added in as normal via an `<input type="radio">` tag.

Example:

`<input type="radio" id="inputID" class="input"></input>`