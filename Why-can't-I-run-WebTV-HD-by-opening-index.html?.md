It isn't recommended to run WebTV HD by opening `index.html` directly in your browser because of cross-origin problems: any content inside the main iframe is seen as cross-origin, even if it's from the same origin, your local disk. This prevents some features of WebTV HD from functioning as intended (such as the display tag and statusbar audioscope.)

## What can I do instead?

You can run WebTV HD from a local server instead. Sure, it's a bit complicated to set up, but if you're building a website, you should have one anyway. Since it's the simplest to set up, let's go with Nginx.

First, head on over to [the download page for Nginx](http://nginx.org/en/download.html). Download the latest stable version, which should be at the top of the page.

Unzip it and put all WebTV HD content inside the wwwroot folder.

(TODO: Finish server setup tutorial)