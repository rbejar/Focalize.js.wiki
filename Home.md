# An example
You can see it in action at <http://rbejar.github.io/Focalize.js/index.html>.
It is a quick example showing its main features. I will update it as I improve Focalize.js. Currently it is not well prepared for online use: libraries are not minified, a CDN is not used for common JS libraries etc. Besides this, the development version is the only available version for now.

For the impatient :-P, you have [screen captures](https://github.com/rbejar/Focalize.js/wiki/Screen-Captures).

# Browser compatibility
* Desktop: I work in Linux, and for now I test mainly there. It works better in Firefox, and acceptably in Chromium and Opera. It should work also in Chrome, and in any of these browsers in other operating systems. 

* Mobile: It is not the primary target, but it seems that the presentations can be seen in Firefox and Chrome for Android (again, better in Firefox). As of 2013-10-10 I have added basic gesture support, but it is pretty limited for now (see the Change log).

# Change log
* **2013-10-12:** Improved performance with thumbnails. Now they are created at the beginning and reused afterwards. The improvement is clearly noticeable on mobile (only on Firefox-Android for now), but it is the "proper" solution on desktops too.

* **2013-10-10:** Added basic support for gestures. Currently it only works on Firefox in Android. Swipe left/right to go to next/previous slide. Pinch in to go to thumbnails. Tap on a thumbnail to go to that slide. As the thumbnails are generated dynamically, it takes a while for a mobile device to show them.

* **Previously:** Now you can see thumbnails of all your slides (`T`). The current one is highlighted. You can click on any slide and the presentation scrolls to there. Press the `T` to go back to presentation mode (to the same slide where you were).

* **Previously:** The next keys are supported: for next slide `right arrow`, `down arrow`, `return`, `space bar`, `page down`, `N`. For previous slide `left arrow`, `up arrow`, `backspace`, `page up`, `P`. Besides this, left click goes to next slide and right click goes to previous slide.

* **Previously:** The next contents are supported (i.e. an auto-layout is defined for them): "bullet points" (using tags H2,H3,H4), one or two images, an image with caption, a single text element (H2, H3 or H4). There are slides with and without title.
 
