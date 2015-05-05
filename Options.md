## Options

**autoStart** (*bool*; default: `false`) - autoplay right after data load

**delay** (*int*; defult: `5000`) - delay in miliseconds between carousel moves

**speed** (*int*; default: `500`) - speed of animation in miliseconds

**itemsCustom** (*array of two-int arrays*; default: `[ [0, 1], [480, 2], [768, 3] ]`) - breakpoints for carousel container width in pixels, eg. if container is at least 480 px wide, then 2 slides are visible, if 720 px - 3 slides.
        
**vertical** (*bool*; default: `false`) - create vertical carousel

**slidesData** (*array*; default: `[]`) - data used to prepare slides; **must be provided before initializing carousel!**

**slideRender** (*function(element, data)*; default: `null`) - whenever slide is rendered, this function is called. The **element** is a slide HTMLelement object that is to be changed using the **data** (one element of *slidesData* array); **must be provided before initializing carousel!**

**plugData** (*mixed*; default: `undefined`) - extra data to be used to fill up carousel when there is not enough slides data (length(slidesData) < number\_of\_visible\_slides); omit this param if you don't want to fill up

**stopPropagation** (*bool*; default: `true`) - prevent event propagation

**setupCallback** (*function()*; default: `null`) - called just before the end of the carousel setup; useful for creating pagination

**callback** (*function()*; default: `null`) - called right after carousel movement; useful for updating pagination

**disableScroll** (*bool*; default: `false`) - disable page scrolling with touch if the touchstart event was called on carousel