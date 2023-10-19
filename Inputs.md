Due to the way the theme works, you'll have to add some inputs in a specific way. Inputs can optionally have the `input` class so the selection box doesn't turn green when selecting them (which reflects real WebTV behavior).

## Text inputs

These can generally be added in as normal via an `<input type=text>` tag. Password fields and other text-based fields should work the same.

### Example:
```
<input type=text name=textboxName placeholder=Placeholder class=input></input>
```

### Result:
![A text box that says "Placeholder".](https://i.imgur.com/jsOvfpj.png)

## Buttons
These can be added in as normal via a `<button>` tag.

### Example:
```
<button>Button Text</button>
```

### Result:
![Button, with the label "Button Text".](https://i.imgur.com/i5kROqT.png)

If you want the button to use the alternate/service-page style, use the `ButtonBorder2` class.

### Example:
```
<button class=ButtonBorder2>Button Text</button>
```

### Result:
![Alternate button, with the label "Button Text".](https://i.imgur.com/FsSQnjc.png)

## Checkboxes

These can generally be added in as normal via an `<input type=checkbox>` tag.

### Example:
```
<input type=checkbox class=input></input>
```

### Result:
![Unchecked.](https://i.imgur.com/GlTuyCu.png) ![Checked.](https://i.imgur.com/OFB3Hfx.png)

## Radio buttons

These can generally be added in as normal via an `<input type=radio>` tag.

### Example:
```
<input type=radio class=input></input>
```

### Result:
![Unchecked.](https://i.imgur.com/0tljzdD.png) ![Checked.](https://i.imgur.com/YUERASE.png)