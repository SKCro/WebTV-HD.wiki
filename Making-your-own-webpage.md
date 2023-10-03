If you'd like to make your own website using this project, you can modify ``PageStyleGuide.html``. There are plenty of code comments in there that tell you what each element does.

# Customizing the HTML (adding text and images)

If you'd like to add content to your page, such as text, images, or a YouTube video, you can do that by modifying the HTML. Clone the repo and unzip it if needed, then open ``PageStyleGuide.html`` in any text editor. You should see the HTML code.

## Changing the page title

To change the page title, look for the ``<title>`` tag near the top and change the text contained within it. This is your page's title, and will be reflected on the status bar and in the browser tab.

## Adding content to the page

To add content to the page, scroll down until you find "This is a header". Change that text to whatever text you'd like to have as a header. If you'd rather not have header text, remove the entire ``<h1>`` tag.

To add text content to the page, edit what's inside the ``<p>`` tag to fit your liking. To add a new paragraph, add another ``<p>`` tag. Make sure to end each paragraph with ``</p>``.

### Adding images

To add images to the page, copy the image you'd like to embed to the "images" folder inside the folder you cloned the repo to. Note the file name. Now, go back to the HTML and go to wherever you want the image to be inserted and insert an ``<img>`` tag, and have the ``src`` attribute point to the image name, with ``images\`` preceding it. Add alt text with the ``alt`` attribute. This text appears if the image is unable to load. It's also read aloud by screen readers.

For example, if you had an image named "Image.png", you'd add this to the code:

``<img src="images\Image.png" alt="Alt text. Use this to describe your image."></img>``

If you want to have the image expand when clicked, use this code instead, changing the ``href`` and ``src`` attributes to point to your image:

``<a href="images\Image.png" class=clickable><img src="images\Image.png" alt="Alt text. Use this to describe your image."></img></a>``

### Embedding YouTube videos

Go to the YouTube video you'd like to embed, and click "Share." Click on "Embed" and paste the embed code into the HTML where you'd like it to appear. If you need it to appear on an new line, put ``<br>`` before you paste the embed code.

## Customizing the CSS (the style/theme)

If you'd like to customize an aspect of the page that isn't in the HTML, look in the CSS. Most of the main styles are in ``style.css``. Open that up with a text editor. See those names beginning with ``.``? Those are **classes**. They tell the browser which element to apply the style to. For example, if you want to modify the sidebar color, look for the ``.sidebar`` class and modify the ``background-color`` attribute. If you'd like to make a gradient instead, change that ``background-color`` to a ``background-image`` and set it to ``linear-gradient(to bottom, #F0F0F0, #191919);``, replacing the color values with a color of your choice.

An easy way to get started with modifying the CSS is with **Inspect Element**: it's included with most browsers and can be accessed by right-clicking anywhere on the page when it's open in your browser and clicking "Inspect". From there, use the element picker to highlight an element and use the CSS inspector at the bottom (or to the side, depending on your browser) to change attributes applied to that element. This is a great way to mess with the CSS because it displays your changes in real-time as you make them. Don't forget to save your changes when you're done! Press Ctrl+S while focused on the Inspect window - That should save any changes you've made to the CSS.

