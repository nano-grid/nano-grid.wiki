# nn-dropdown

The **nn-dropdown** is a Web Component for creating toggleable dropdown panels. It renders a button trigger using a label or an icon and displays its inner content as the dropdown menu. It automatically closes when clicking outside.

## Usage

with label
```html
<nn-dropdown label="Options">
  <ul>
    <li>Item1</li>
    <li>Item2</li>
  </ul>
</nn-dropdown>
```

with icon
```html
<nn-dropdown icon="chevron-down">
  <div class="menu">
    <button>Profile</button>
    <button>Logout</button>
  </div>
</nn-dropdown>
```

## Attributes
| Attribute | Description |
|-|-|
| label | Sets the text content of the trigger button. |
| icon | Adds an **nn-icono** inside the button trigger using the given class. |