# nn-btn

The **nn-btn** is a Web Component for rendering styled buttons or links with customizable background colors. It uses a dynamic text color based on the background for contrast and accessibility.

## Usage

button tag
```html
<nn-btn
  color="#4caf50"
>
  OpenModal
</nn-btn>
```

anchor tag
```html
<nn-btn
  color="#222222"
  link
  download
  href="..."
>
  DownloadLink
</nn-btn>
```

## Attributes

| Attribute | Description |
|-|-|
| color | Background color of the button or link |
| link | If present, renders an a element instead of button |

## CSS Variables

| Variable | Description |
|-|-|
| --nn-btn-color | Background color |
| --nn-btn-text-color | Text color |