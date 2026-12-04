
# CSS Selector Answers

## 1. Element Selector

An element selector targets HTML elements using their tag names.

Example:

```css
h1 {
    color: white;
}
```

This selects all h1 elements on the webpage.

## 2. Class Selector

A class selector targets HTML elements using their class attribute. It starts with a dot (.).

Example:

```css
.product {
    background-color: white;
}
```

This selects all elements with the class name "product".

## 3. ID Selector

An ID selector targets an element using its unique ID. It starts with a hash (#).

Example:

```css
#products {
    padding: 20px;
}
```

This selects the element with the ID "products".

## 4. Descendant Selector

A descendant selector targets elements located inside another element, regardless of how deeply nested they are.

Example:

```css
.featured button {
    background-color: navy;
}
```

This selects buttons located anywhere inside an element with the class "featured".

## 5. Child Selector

A child selector targets elements that are direct children of another element. It uses the greater-than (>) symbol.

Example:

```css
.product > button {
    padding: 10px;
}
```

This selects buttons that are direct children of elements with the class "product".

## 6. Pseudo-class Selector

A pseudo-class selector targets an element based on its state or position. It uses a colon (:).

Example:

```css
button:hover {
    background-color: darkgreen;
}
```

This changes the button background colour when the mouse pointer moves over it.

Another example:

```css
button:disabled {
    cursor: not-allowed;
}
```

This targets buttons that are disabled.
