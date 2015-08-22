## MagicZoom.js Wiki
### A jQuery image-zoom plugin that works with mouse and touch events and is compatible with bootstrap 3.3.5
***
### Basic implementation
The plugin must be attached to a < img > element to work.
```javascript
$(document).ready(function(){
    $("#yourelement").magicZoom();
});
```
### Options
```javascript
$(document).ready(function(){
    $("#yourelement").magicZoom({
        cursor: pointer,
        allowzoom: true    
    });
});
```
### This is the current list of options:
* cursor: change the mouse cursor. Default: crosshair.
* allowzoom: allow zooming the image. Default: false.
* minzoom: set the min zoom value. Default: 2.
* max: set the max zoom value. Default: 8.

### You can see more examples [MagicZoom Website](http://artdroidev.com)
