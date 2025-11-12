# nn-caja

The **nn-caja** is a Web Component that acts as a styled container. It supports dynamic layout adjustments using custom padding and max-width values via attributes.

## Usage

```sh
<nn-caja
  padding="2rem"
  max-width="800px"
>
  <p>This content is inside a padded box.</p>
</nn-caja>
```

## Attributes

| Attribute | Description |
| - | - |
| padding | Sets the padding around the content inside the caja. Accepts any valid CSS length unit (e.g., 1rem, 16px). |
| max-width | Limits the maximum width of the component. Accepts any valid CSS length unit. |

## CSS Variables

| Variable | Description |
| - | - |
| --nn-caja-padding | Internal variable set based on the padding attribute. Can be used in custom styles. |
| --nn-caja-max-width | Internal variable set based on the max-width attribute. Useful for layout styling. |