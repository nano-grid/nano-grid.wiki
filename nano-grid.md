# nn-fila

The **nn-fila** is a flexible row container Web Component. It’s designed to lay out children in a horizontal flow with customizable gaps and inline padding, using CSS variables to control spacing dynamically.


## Usage
```html
<nn-fila gap="1rem" padding-inline="1.5rem">
  <div>Column A</div>
  <div>Column B</div>
  <div>Column C</div>
</nn-fila>
```

## Attributes

| Attribute | Description |
|-|-|
| gap | Sets the horizontal spacing between children (via --nn-fila-gap). |
| padding-inline | Controls the left and right padding of the row (via --nn-fila-padding-inline). |

# nn-pilar
The **nn-pilar** component defines a column inside an <nn-fila> row. Its width is set via a size attribute, allowing fixed values, percentages, or even dynamic calc() expressions.

## Usage

```html
<nn-fila gap=".5rem">
  <nn-pilar size="150px">Fixed</nn-pilar>
  <nn-pilar size="100%-150px - .5rem">Flexible</nn-pilar>
</nn-fila>
```

## Attributes

| Attribute | Description |
|-|-|
| size | Controls the width of the column. Supports fixed units (e.g., 200px), relative units (e.g., 20%), or expressions like 100% - 1rem. If it includes math operators, it’s wrapped in calc(...). |