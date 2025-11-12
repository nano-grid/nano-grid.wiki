# nn-icono

The nn-icono component displays symbolic icons using a custom icon font (like IcoMoon) and the --nn-icono CSS variable. All icons must be provided via CSS classes mapped to characters from your font.

## Usage
Example icon using a class that sets the correct glyph

```html
<nn-icono class="arrow-angle"></nn-icono>
```

Rotated using a predefined angle

```html
<nn-icono class="arrow-angle" rotate="90deg"></nn-icono>
```

Using direction short hand instead of angle

```html
<nn-icono class="arrow-angle" direction="left"></nn-icono>
```

## Attributes
| Attribute | Description |
|-|-|
| rotate | Rotates the icon using a CSS degree value. Accepts any valid rotation like 90deg, 180deg, or -45deg |
| direction | Human-readable directions like up, down, left, or right, mapped to the corresponding rotation values. |

## Styling

You must define your icon font via font-family and link character codes to CSS classes. These classes set the --nn-icono variable using content values from the font.

```css
// Example CSS
nn-icono {
  font-family: "icomoon"!important;
}
nn-icono.arrow-angle {
  --nn-icono: "\2304";
}
nn-icono.arrow-angle-double {
  --nn-icono: "\21e3";
}
```

For consistency, use :before to render the icon, controlled by the --nn-icono variable and optionally rotated using --nn-icono-direction.