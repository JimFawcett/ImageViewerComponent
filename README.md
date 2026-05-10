# ImageViewerComponent

A zero-dependency vanilla JavaScript [W3C Web Component](https://www.w3.org/TR/components-intro/) that displays an image with a caption bar and click-to-zoom interaction.  It is implemented as a Custom Element with Shadow DOM encapsulation — both part of the W3C Web Components standard — so it drops into any page as a native HTML element with no framework required.

Clicking the image enlarges it; clicking the caption bar shrinks it back.  The component is `inline-block` so it can be floated next to prose, placed in a grid, or used inline.

## Demo

Open `ImageViewerComponent.html` in a browser to see the component floating beside body text with full zoom interaction.

<img src="pictures/ImageViewerComponent.png" width="400" alt="ImageViewerComponent demo">

## Installation

Copy `js/ImageViewer.js` into your project and load it with a script tag.  No build step or package manager required.

```html
<script src="path/to/ImageViewer.js" defer></script>
```

## Usage

```html
<image-viewer
  img-src="pictures/photo.jpg"
  img-width="400"
  bg-color="#f9f9f9"
  title-bg-color="#ccc"
  style="float: right;">
  Figure 1. Cape Cod, 2012
</image-viewer>
```

The text content between the tags becomes the caption displayed in the title bar.  Set `img-width` to the starting pixel width; height scales automatically.  Use `style="float:right;"` or `style="float:left;"` to wrap the component with surrounding text.

## API

### Attributes

Attributes are read once when the element is constructed.  Set them in HTML before the element is registered, or via `setAttribute` before the element is connected to the DOM.

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `img-src` | URL string | `''` | Path or URL of the image to display. |
| `img-width` | Number (px) | `400` | Starting display width of the image in pixels.  Height scales proportionally. |
| `bg-color` | CSS color | `white` | Background color of the component frame.  Accepts any CSS color value or variable, e.g. `var(--light)`. |
| `title-bg-color` | CSS color | `transparent` | Background color of the caption bar. |

### Default Slot

The element's text content is placed in the caption bar via the default slot:

```html
<image-viewer img-src="chart.png">Figure 2. Quarterly results</image-viewer>
```

### CSS Custom Properties

The component reads two CSS custom properties from the host page for theme integration:

| Property | Used for | Fallback |
|----------|----------|----------|
| `--light` | Outer wrapper background | `white` |
| `--dark` | Border color and caption text | `#333` |

Define these on a parent element or `:root` to theme the component:

```css
:root {
  --light: #f5f0e8;
  --dark:  #2c2c2c;
}
```

### Shadow DOM Parts

The caption bar is exposed as a named part for external styling:

```css
image-viewer::part(title) {
  font-size: 0.85rem;
  letter-spacing: 0.05em;
}
```

### Interaction

| Action | Effect |
|--------|--------|
| Click the image | Enlarges the image by 20% (scale factor ×1.2). |
| Click the caption bar | Shrinks the image by ~17% (scale factor ÷1.2). |

Repeated clicks accumulate, allowing the image to be zoomed in or out by any amount.

## Browser Support

`ImageViewerComponent` uses three W3C Web Component specifications:

| Specification | Purpose |
|---------------|---------|
| [Custom Elements v1](https://www.w3.org/TR/custom-elements/) | Defines `<image-viewer>` as a native HTML element |
| [Shadow DOM v1](https://www.w3.org/TR/shadow-dom/) | Encapsulates internal styles and structure |
| [HTML Slots](https://html.spec.whatwg.org/multipage/scripting.html#the-slot-element) | Exposes the default slot for caption text |

Supported in all modern browsers (Chrome, Edge, Firefox, Safari).

## File Structure

```
ImageViewerComponent/
├── ImageViewerComponent.html   demo page
├── js/
│   └── ImageViewer.js          component source (~97 lines)
├── css/
│   └── TwoPanelComponentWithMarkersAndClick.css   layout styles for demo
└── pictures/
    └── Helmet_CapeCod_2012.jpg  demo image
```

## License

&copy; James Fawcett — use freely with attribution.
