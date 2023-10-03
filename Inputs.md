Due to the way the theme works, you'll have to add some inputs in a specific way. All inputs must have the ``input`` class so the selection box doesn't turn green when selecting them.

## Text inputs

These can generally be added in as normal via an ``<input type=text>`` tag. Password fields and other text-based fields should work the same.

Example:

``<input type="text" name="textboxName" id="textboxID" placeholder="Placeholder" class="input">``

## Buttons

Currently, you have to use ``<input type="submit">`` or ``<input type="button">`` to add a WebTV-style button to the page. This will change in the future, but you'll have to do that for right now.

Example:

``<input type="submit" value="Label" class="input">``

or

``<input type="button" value="Label" class="input">``

If you want the selection box to highlight your button in green (like other page elements), remove the input class.

## Checkboxes

These have to be added in a specific way. Generally, you can add a checkbox to a page by using this code:

```
<div class="webtv-checkbox">
  <input type="checkbox" id="checkboxID" class="input"><div class="checkmark">✔</div>
</div>
```

Breaking it down:

The first div is required because the CSS specifies that all checkboxes in a ``webtv-checkbox`` div have a specific style. I'll explain why I didn't just apply them to all checkboxes later.

The ``<input>`` is a pretty standard checkbox. The ``input`` class just tells the selection box code not to turn the box green when it's clicked on.

The ``checkmark`` div is responsible for the custom checkmark style. You can use pretty much any character for it, but the checkmark symbol provided is recommended for accuracy. This div is also the reason why I can't just theme all checkbox inputs: CSS doesn't allow for customized checkboxes, so I have to hide the original and use a couple of divs to handle the appearance of the checkmark.

## Radio buttons

These can generally be added in as normal via an ``<input type="radio">`` tag.

Example:

``<input type="radio" id="inputID" class="input"></input>``

