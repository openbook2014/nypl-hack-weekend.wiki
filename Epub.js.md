Browser-based library for rendering EPUB files, pre-integrated with Hypothes.is annotation support

See: [https://github.com/futurepress/epub.js/](https://github.com/futurepress/epub.js/)

###Getting Started

You can get the build code at:
https://github.com/futurepress/epub.js/releases/download/v0.1.8/epub.js

Setup a element to render and some controls:
```
<div onclick="Book.prevPage();">‹</div>
<div id="area"></div>
<div onclick="Book.nextPage();">›</div>
```
Create the new ePub, and then render it to that element:
```
<script>
    var Book = ePub("url/to/book/");
    Book.renderTo("area");
</script>
```
For the rest check out the [Documentation](https://github.com/futurepress/epub.js/blob/master/documentation/README.md) or say hi to Fred, AJ or Jake.
