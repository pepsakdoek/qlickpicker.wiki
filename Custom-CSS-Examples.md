# Custom CSS Examples for qlickpicker

You can use the "Add CSS Rules" section in the "Custom CSS" tab to customize the appearance of your qlickpicker visualization. Here are some examples of common customizations.

## General Font Styles

You can change the font family, size, and color for the entire component.

```css
/* Change the font for all text in the component */
#qlikpicker-container, #qlikpicker-header {
    font-family: Arial, sans-serif;
    font-size: 14px;
    color: #333333;
}
```

## Header Styles

You can style the header text (the dimension name).

```css
/* Make the header text bold and a different color */
.qlikpicker-dim-name {
    font-weight: bold;
    color: #005c99;
}
```

## Item/Cell Styles

These examples show how to change the appearance of the individual cells.

### Cell Size

You can control the size of each cell.

```css
/* Set a fixed width and height for each cell */
.qlikpicker-item {
    width: 100px;
    height: 50px;
    padding: 5px; /* Add some padding inside the cells */
}
```

### Cell Borders

You can change the border of the cells.

```css
/* Add a solid border to each cell */
.qlikpicker-item {
    border: 1px solid #cccccc;
    border-radius: 4px; /* Optional: adds rounded corners */
}
```

### Alignment

You can control the vertical and horizontal alignment of the text within each cell.

```css
/* Center text both vertically and horizontally */
.qlikpicker-item {
    display: flex;
    align-items: center; /* Vertical alignment */
    justify-content: center; /* Horizontal alignment */
    text-align: center; /* For multi-line text */
}

/* Align text to the top */
.qlikpicker-item {
    display: flex;
    align-items: flex-start;
}

/* Align text to the bottom */
.qlikpicker-item {
    display: flex;
    align-items: flex-end;
}
```

## Selection Colors

You can change the colors of selected and unselected items.

```css
/* Change the background and text color of selected items */
.qlikpicker-item.selected {
    background-color: #007bff; /* A blue background */
    color: white; /* White text */
    border-color: #0056b3; /* A darker blue border */
}

/* Change the background and text color of unselected items on hover */
.qlikpicker-item.not-selected:hover {
    background-color: #f0f0f0; /* A light gray background on hover */
}
```
