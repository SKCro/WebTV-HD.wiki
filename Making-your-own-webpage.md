# NOTE: Since WebTV HD has moved on from being a simple website theme, this info, while it still applies, is not enough to create a full website. I might revamp this page into a full tutorial sometime, but who knows when.

If you'd like to make your own webpage (or even website) using this project, you can modify `MainTemplate.html`. There are plenty of code comments in there that tell you what each element does.

# Customizing the HTML (adding text and images)

If you'd like to add content to your page, such as text, images, or a YouTube video, you can do that by modifying the HTML. Clone the repo (instructions on how to do this are in the [readme](https://github.com/SKCro/WebTV-HD#how-do-i-use-this)), unzip it, then open `MainTemplate.html` in any text editor. You should see the HTML code.

## Changing the page title

To change the page title, look for the `<title>` tag near the top and change the text contained within it. This is your page's title, and will be reflected on the status bar and in the browser tab.

For example, if you wanted to have your page name set to "My Website!", your code would look like this:
```
<title>My Website!</title>
```

## Adding content to the page

You'll want to put your page content inside that big, empty `main-content` div. It has blank spaces to fill in.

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

To add a manual line break, simply ending your paragraph and starting a new one is enough. Example:
```
<p>This text is on one line.</p>
<p>This text is on another line.</p>
```
If you need to add a line break mid-paragraph, use `<br>`. This tag doesn't need to be closed, unlike the others. Example:
```
<p>This text is on one line.<br>This text is on another line.</p>
```

### Styling certain elements
Need to style a block of text or other element? Wrap it in a `<div>` and give it a `class`, like this:
```
<div class=class-name-here>This is text inside a div element.</div>
```
Then style that class using CSS (which will be elaborated on later):
```
.class-name {
  /* Styles go here */
}
```
Let's say you want a block of text to have a border around it, and that the `green-border` class specifies a green border that's 2 pixels thick. Your code would look like this:
```
<div class=green-border>This text has a border around it. <i>Fancy!</i></div>
```

Now, let's say you wanted a blue border that's 4 pixels thick instead. Your code would look like this:
```
<div style="border: 4px solid blue;">This text has a thick blue border around it. <b>Fancy!</b></div>
```

### Linking other pages

If you want to link to another page, whether on your website or somewhere else on the web, you'll need to add links in a certain way.

Normally, if you want to add a link to a page, you'd use this code:
```
<a href="https://example.com/page">Link Text</a>
```
However, due to the way my code works, you'll want to use this instead:
```
<a class=clickable onclick="linkHandler('https://example.com/page');">Link Text</a>
```
For example, if you wanted to link to `google.com` and use the text "Google", you would use this code:
```
<a class=clickable onclick="linkHandler('https://google.com/');">Google</a>
```
Let's break it down:
`<a>` is the anchor tag, used to link to other pages.
The `class=clickable` bit denotes that the selection box can wrap around the link.
The `onclick` attribute tells the browser to execute a certain piece of code when the link is clicked. In this case, it uses `linkHandler` to go to `https://google.com`.

### Making tables
Tables are a bit complicated, but they're relatively easy once you get the hang of them!

Example table:
```
<table>
  <tbody>
    <tr>
      <td>Data block 1, row 1</td>
      <td>Data block 2, row 1</td>
    </tr>
    <tr>
      <td>Data block 1, row 2</td>
      <td>Data block 2, row 2</td>
    </tr>
  </tbody>
</table>
```

That first `<table>` tag signifies the start of a table. The `<tbody>` tag signifies the table's **body**, or main contents. `<tr>` and `<td>` are **table row** and **table data** respectively. Many `<td>`s are grouped under a `<tr>`.

If tables are still a bit complicated for you, here are a couple of templates you can modify:

**Table with 3 rows and 2 columns**
```
<table>
  <tbody>
    <tr>
      <td>Data column 1, row 1</td>
      <td>Data column 2, row 1</td>
    </tr>
    <tr>
      <td>Data column 1, row 2</td>
      <td>Data column 2, row 2</td>
    </tr>
    <tr>
      <td>Data column 1, row 3</td>
      <td>Data column 2, row 3</td>
    </tr>
  </tbody>
</table>
```

**Table with 2 rows and 3 columns**
```
<table>
  <tbody>
    <tr>
      <td>Data column 1, row 1</td>
      <td>Data column 2, row 1</td>
      <td>Data column 3, row 1</td>
    </tr>
    <tr>
      <td>Data column 1, row 2</td>
      <td>Data column 2, row 2</td>
      <td>Data column 3, row 2</td>
    </tr>
  </tbody>
</table>
```

You can put basically anything in a column, not just text.

### Adding images

To add images to the page, copy the image you'd like to embed to the "images" folder inside the folder you cloned the repo to. Note the file name of the image you copied. Now, go back to the HTML and go to wherever you want the image to be inserted and insert an `<img>` tag, and have the `src` attribute point to the image name, with `images\` preceding it. Add alt text with the `alt` attribute. This text appears if the image is unable to load. It's also read aloud by screen readers.

For example, if you had an image named "Image.png", you'd add this to the code:
```
<img src="images\Image.png" alt="Alt text. Use this to describe your image."></img>
```
If you want to have the image expand when clicked, use this code instead, putting the path to your image inside the linkHandler function:
```
<img src="images\Image.png" alt="Alt text. Use this to describe your image." class=clickable onclick="linkHandler('images/Image.png');"></img>
```

### Embedding audio and video

You can embed audio clips directly onto a page for user playback via the `<audio>` tag.
(You can't autoplay them unless the user specifically allows that - modern browsers have security policies that prevent autoplay without user consent.)

Example:
```
<audio controls src=audio/sound.mp3>This text appears if the browser can't load the audio.</audio>
```
Breaking it down:
* The `controls` attribute tells the browser to show controls. Without it, the audio file will be completely invisible and won't appear on the page.
* The `src` attribute tells the browser where to find the audio file.

A similar thing can be done for videos, but with the `<video>` tag.

Example:
```
<video controls src=videos/video.mp4>This text appears if the browser can't load the video.</video>
```

This works basically the same as `<audio>`, except that your video will still appear even if you don't add the `controls` attribute (the controls simply won't appear).

### Embedding YouTube videos

Go to the YouTube video you'd like to embed, and click "Share." Click on "Embed" and paste the embed code into the HTML where you'd like it to appear. If you need it to appear on an new line, put `<br>` before you paste the embed code.

### Adding code comments

You can add code comments by wrapping `<!-- -->` around any text. Anything inside a comment will be ignored by the browser.

Example:
```
<!-- This comment won't appear anywhere on the page. -->
```
Make sure to close the comment tag properly! Not closing them can end up in the browser treating everything after `<!--` as a comment (even if it's valid HTML), causing half of your page to vanish.

# Customizing the CSS (the style/theme)

If you'd like to customize an aspect of the page that isn't in the HTML, look in the CSS. Most of the main styles are in `style.css`.

Open that up with a text editor. See those names beginning with `.`? Those are **classes**. They tell the browser which element to apply the style to. 

For example, if you want to modify the sidebar color, look for the `.sidebar` class and modify the `background-color` attribute. If you'd like to make a gradient instead, change that `background-color` to a `background-image` and set it to `linear-gradient(to bottom, #004488, #002244);`, replacing the color values with colors of your choice.

An easy way to get started with modifying the CSS is with **Inspect Element**: it's included with most browsers and can be accessed by right-clicking anywhere on the page when it's open in your browser and clicking "Inspect".

From there, use the element picker to highlight an element and use the CSS inspector at the bottom (or to the side, depending on your browser) to change attributes applied to that element.

This is a great way to mess with the CSS because it displays your changes in real-time as you make them. Don't forget to save your changes when you're done! Press Ctrl+S while focused on the Inspect window - That should save any changes you've made to the CSS. Need to revert your changes? Simply reload the page (provided you haven't saved them yet).

No clue where to start? Here are some common CSS tags to jump-start your ideas:

### `border`
This is a shorthand tag that defines a border around a certain element. Let's say you want green border that's 2 pixels thick. Your CSS would look like this:
```
.green-border {
  border: 2px solid green;
}
```
Now, let's say you wanted the border to be 4 pixels thick instead. You would change it to this:
```
.green-border {
  border: 4px solid green;
}
```

### `width`
This simply specifies the width of an element. May not apply to some elements.

Example:
```
.example-class {
  width: 400px;
}
```

### `height`
This simply specifies the height of an element. May not apply to some elements.

Example:
```
.example-class {
  height: 300px;
}
```

### `color`
Specifies the color of text within the element.

Example:
```
.white-text {
  color: white;
}
```

### `background-color`
Specifies the background color of the element.

Example:
```
.black-background {
  background-color: black;
}
```

### `opacity`
Specifies how transparent an object is, from 0% (invisible) to 100% (not transparent).

Example:
```
.transparent { /* Half-transparent element */
  opacity: 50%
}
```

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

### `<hr>`
Horizontal rule. Adds a thin, horizontal bar to wherever it's placed. Preferably placed after the end of a paragraph. Often used to separate data.

Example:
```
<p>This is some text.</p>
<hr>
<p>This is some different text that's unrelated to the text above.</p>
```

### `<a>`
Anchor tag. Denotes links to other pages.

Example:
```
<a class=clickable onclick="linkHandler('https://example.com');">Link text</a>
```

### `<img>`
Denotes images. The `src` attribute tells the browser where the image is. The `alt` attribute is used to describe the image to screen readers.

Example:
```
<img src=images/flower.png alt="A lovely blue flower."></img>
```

### `<ol>`
Ordered list. Used when the order of items is important.

Example:
```
<ol>Items
  <li>Item 1</li>
  <li>Item 2</li>
  <li>Item 3</li>
</ol>
```

### `<ul>`
Unordered list. Used when the order of items isn't important. Items will have a bullet point next to them.

Example:
```
<ul>Items
  <li>Item 1</li>
  <li>Item 2</li>
  <li>Item 3</li>
</ul>
```

### `<li>`
List item. Used within lists to denote different items. Examples above.

### `<table>`
Used to create tables of data. These are kinda complicated, so here's an example:

```
<table>
  <tbody>
    <tr>
      <td>Data block 1, row 1</td>
      <td>Data block 2, row 1</td>
    </tr>
    <tr>
      <td>Data block 1, row 2</td>
      <td>Data block 2, row 2</td>
    </tr>
  </tbody>
</table>
```

Breaking it down:
* `<table>`: Signifies the start of a table.
* `<tbody>`: Specifies the start of the table's **body**, or content.
* `<tr>`: Short for "table row". Assigns a particular set of `<td>`s to a row.
* `<td>`: Short for "table data". Put data inside these - they act as cells.

### `<audio>`
Used to embed audio files into a page. Add the `controls` attribute to have visible audio controls. Otherwise, the audio controller won't be visible on the page.

Example:
```
<audio controls src=audio/sound.mp3>This text appears if the browser can't load the audio.</audio>
```

### `<video>`
Embeds a video file onto a page. Won't work for YouTube videos, see the "[Embedding YouTube Videos](#embedding-youtube-videos)" section instead.

Example:
```
<video controls src=videos/video.mp4>This text appears if the browser can't load the video.</video>
```

### `<!-- -->`
A code comment. Anything inside will be ignored by the browser (anything inside it won't show up on the page). Useful for hiding certain elements temporarily or adding documentation to your code.

Example:
```
<!-- This is a code comment that will be ignored by the browser. -->
```

# Can you make a website for me?
I don't currently have a page-creation service, but for right now, you can DM me on Discord (`SKCro`) and I'll see what I can do.

I plan to offer a paid service later (although it will be pretty cheap, think $2 per page or something like that).