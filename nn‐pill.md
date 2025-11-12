# nn-pill

The **nn-pill** component is a compact, colored label used for inline badges, tags, or indicators. It automatically adapts its text color based on the background for accessibility, or you can override it.

## Usage

basic usage
```html
<nn-pill color="#673ab7">Primary</nn-pill>
```

with text color
```html
<nn-pill color="#ffd600" text-color="#000">Highlight</nn-pill>
```

## Attributes

| Attribute | Description |
|-|-|
| color | Sets the background color of the pill using any valid CSS color. |
| text-color | Optional. Overrides the automatic text color and sets a custom one. |