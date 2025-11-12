# nn-code

The **nn-code** is a Web Component for displaying syntax-highlighted JavaScript, HTML, CSS code. It safely escapes characters and highlights reserved words, strings, comments, numbers, booleans, and brackets.

## Usage
```html

<nn-code>
  // example code preview
  import { get } from 'module'

  const example = true
</nn-code>
```

## Highlight Classes

| Class | Description |
| - | - |
| nn-reserved | Reserved keywords like import, new |
| nn-boolean | Boolean values like true, false |
| nn-string | Quoted strings |
| nn-comment | Single- and multi-line comments |
| nn-number | Numeric literals |
| nn-type | HTML-like tags such as **div** |
| nn-parenthesis | Brackets, braces, and parentheses |
| nn-n-line | Line breaks |
| nn-tab | Tabs |
| nn-space | Spaces |