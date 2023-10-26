If you'd like to make your own website using this project, you can modify `MainTemplate.html`. There are plenty of code comments in there that tell you what each element does.

# Customizing the HTML (adding text and images)

If you'd like to add content to your page, such as text, images, or a YouTube video, you can do that by modifying the HTML. Clone the repo (instructions on how to do this are in the [readme](https://github.com/SKCro/WebTV-HD#how-do-i-use-this)), unzip it, then open `MainTemplate.html` in any text editor. You should see the HTML code.

## Changing the page title

To change the page title, look for the `<title>` tag near the top and change the text contained within it. This is your page's title, and will be reflected on the status bar and in the browser tab.

For example, if you wanted to have your page name set to "My Website", your code would look like this:
```
<title>My Website!</title>
```

## Adding content to the page

You'll want to put your page content inside that big, empty `main-content` div. Remove the first code comment and put stuff there.

To add a header (large yellow text), use `<h1>`-`<h6>`. For example:
```
<h1>This is a header.</h1>
<h2>This is a smaller header.</h2>
<h4>This is a very small header.</h4>
<h6>This is the smallest header.</h6>
```

To add text content, put `<p>` on a new line and start typing! Don't worry about line-breaks - those will be handled for you. Once your paragraph is complete, add `</p>` to the end. Make sure to do this at the end of every paragraph, or the page might look weird.

A typical text paragraph looks like this:
```
<p>Hello world! This is generic text content.</p>
```

If you want to make certain text **bold** or *italic*, use the `<b>` and `<i>` tags respectively.
Take this paragraph for example.
```
<p>This text should be normal. This text should be bold. This text should be italic.</p>
```
Let's make the bold text **bold** like it should be, and do the same with the *italic* text.
```
<p>This text should be normal. <b>This text should be bold.</b> <i>This text should be italic.</i></p>
```
Make sure to close the tags, or else everything on the page will end up bold or italic.

### Adding images

To add images to the page, copy the image you'd like to embed to the "images" folder inside the folder you cloned the repo to. Note the file name of the image you copied. Now, go back to the HTML and go to wherever you want the image to be inserted and insert an `<img>` tag, and have the `src` attribute point to the image name, with `images\` preceding it. Add alt text with the `alt` attribute. This text appears if the image is unable to load. It's also read aloud by screen readers.

For example, if you had an image named "Image.png", you'd add this to the code:
```
<img src="images\Image.png" alt="Alt text. Use this to describe your image."></img>
```
If you want to have the image expand when clicked, use this code instead, changing the `href` and `src` attributes to point to your image:
```
<a href="images\Image.png" class=clickable><img src="images\Image.png" alt="Alt text. Use this to describe your image."></img></a>
```
### Embedding YouTube videos

Go to the YouTube video you'd like to embed, and click "Share." Click on "Embed" and paste the embed code into the HTML where you'd like it to appear. If you need it to appear on an new line, put `<br>` before you paste the embed code.
## Customizing the CSS (the style/theme)

If you'd like to customize an aspect of the page that isn't in the HTML, look in the CSS. Most of the main styles are in `style.css`.

Open that up with a text editor. See those names beginning with `.`? Those are **classes**. They tell the browser which element to apply the style to. 

For example, if you want to modify the sidebar color, look for the `.sidebar` class and modify the `background-color` attribute. If you'd like to make a gradient instead, change that `background-color` to a `background-image` and set it to `linear-gradient(to bottom, #004488, #002244);`, replacing the color values with colors of your choice.

An easy way to get started with modifying the CSS is with **Inspect Element**: it's included with most browsers and can be accessed by right-clicking anywhere on the page when it's open in your browser and clicking "Inspect".

From there, use the element picker to highlight an element and use the CSS inspector at the bottom (or to the side, depending on your browser) to change attributes applied to that element.

This is a great way to mess with the CSS because it displays your changes in real-time as you make them. Don't forget to save your changes when you're done! Press Ctrl+S while focused on the Inspect window - That should save any changes you've made to the CSS.

## HTML Tag Reference

### `<title>`
Webpage title. Appears on the browser tab and status bar.

Example:
```
<title>My Website!</title>
```

### `<p>`
Denotes a paragraph. Wrap text in this element.

Example:
```
<p>This is a paragraph.</p>
```

### `<b>`
Denotes **bold text**. Text inside this tag will appear **bold**.

Example:
```
<b>This text is bold.</b>
```

### `<i>`
Denotes *italic text*. Text inside this tag will appear in *italics*.

Example:
```
<i>This text is in italics.</i>
```

### `<img>`
Denotes images. The `src` attribute tells the browser where the image is. The `alt` attribute is used to describe the image to screen readers.

Example:
```
<img src=images/flower.png alt="A lovely blue flower."></img>
```
