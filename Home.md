[[images/logo.png|alt=CopCarousel logo|height=150px]]
# Lightweight carousel with touch support and no dependencies

This carousel was created because our team needed lightweight solution that would handle 50+ slides smoothly. Preferably with minimum dependencies. 

## Concept

There are at most 3 * *number\_of\_visible\_slides* elements at once and they are juggled back and forth from the beginning to the end and other way round. So after sliding left, the first element is moved to the end and modified with a new data. With this concept there is no possibility to perform fast, long-distance swiping, so instead if the distance between current and target index is greater than *number\_of\_visible\_slides* the fadeout/fadein is performed.

## Overview

#### Set up your HTML

Include css stylesheet and JS script in your html:

```html
    <link type="text/css" rel="stylesheet" href="src/css/copcarousel.css">
    
    <script type="text/javascript" src="src/js/copcarousel.js"></script>
```

Include the following code in your html:

```html
<div id="carousel" class="cop-carousel-container">
    <div class="cop-carousel">
        <div class="brick">
            <img>
            <span>This div is optional and can be used as a slide template</span>
        </div>
    </div>
</div>
```

#### JavaScript

**Before** the carousel can be started, you need to prepare the data and function for rendering a single slide.
CopCarousel accepts array of data. The data source and structure is up to you as the rendering function is also written by you.

```javascript
var slidesData = [{
        url: "http://www.example.com/1.jpg",
        text: "First picture"
    },
    {
        url: "http://www.example.com/2.jpg",
        text: "Second picture"
    },
    {
        url: "http://www.example.com/3.jpg",
        text: "Third picture"
    }];

function slideRender(slide, data) {
    slide.querySelector('img').src = data.url;
    slide.querySelector('.text').innerText = data.text;
}
```

Having this you can start the carousel

```javascript
var carousel = CopCarousel(document.querySelector('#carousel'), {
    slidesData: slidesData,
    slideRender: slideRender
});
```

That is just a really basic setup. There are no controls included, but they can be easily added using public API methods. More in [[options|Options]] and [[demos|http://tomaszlukasik.github.io/stp.copcarousel]].