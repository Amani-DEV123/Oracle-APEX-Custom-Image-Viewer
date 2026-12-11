# Oracle-APEX-Custom-Image-Viewer

An image viewer built using JavaScript, CSS, and HTML in Oracle APEX.

The idea was to display images in a modal window when clicked, with a toolbar that allows users to zoom in, zoom out, rotate, and move images around the screen.

The functionality was implemented without using an external image viewer library.

## Features

- Preview images in a modal window.
- Zoom in and zoom out.
- Rotate images by 90 degrees.
- Drag images to change their position.
- Close the preview window.
- Works with multiple images on the same page.

## Technologies

- Oracle APEX
- JavaScript
- HTML
- CSS
- jQuery

## Code Examples

### Create the Modal

The modal and its toolbar are added dynamically to the page using jQuery.

```javascript
$("body").append(`
  <div id="image-modal">
    <img id="imageS" src="">

    <div id="image-toolbar">
      <button id="close-modal">Close</button>
      <button id="rotate">Rotate</button>
      <button id="zoom-out">Zoom Out</button>
      <button id="zoom-in">Zoom In</button>
    </div>
  </div>
`);
```

### Open an Image

Each image uses the `clickable-image` class. When clicked, its source is displayed inside the modal.

```javascript
$(document).on("click", ".clickable-image", function () {

    modalImage.src = this.src;

    scale = 1;
    rotation = 0;
    translateX = 0;
    translateY = 0;

    updateTransform();

    modal.style.display = "block";
    toolbar.style.display = "flex";
});
```

### Zoom and Rotate

CSS transforms are used to control image size, rotation, and position.

```javascript
function updateTransform() {
    modalImage.style.transform = `
        translate(-50%, -50%)
        translate(${translateX}px, ${translateY}px)
        scale(${scale})
        rotate(${rotation}deg)
    `;
}
```

### Zoom In

```javascript
scale += 0.5;
updateTransform();
```

### Zoom Out

```javascript
scale = Math.max(0.1, scale - 0.1);
updateTransform();
```

### Rotate

```javascript
rotation += 90;
updateTransform();
```

### Drag & Move

Mouse events are used to move the image around the modal.

```javascript
document.addEventListener("mousemove", (e) => {
    if (!isDragging) return;

    translateX += e.clientX - startX;
    translateY += e.clientY - startY;

    startX = e.clientX;
    startY = e.clientY;

    updateTransform();
});
```

## Usage in Oracle APEX

Add the `clickable-image` class to any image displayed on the page.

```html
<img
    src="IMAGE_URL"
    class="clickable-image"
    alt="Preview Image"
/>
```

The same viewer can be used with multiple images without creating a separate modal for each one.

---
## Demo

![Demo 1](ImageEdite_v2.gif)

---
