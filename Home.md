# **IMPORTANT:** For the filter to work, you must enable "cross-filtering" in the "Setup" tab of your visualization's properties. #

Welcome to the qlickpicker wiki!

## Setup Tab Settings

This page explains the settings available in the "Setup" tab of the qlickpicker visualization and how they affect its behavior.

### Layout Settings

These settings control the visual arrangement of the dimension values.

*   **How to display Dimension:** This setting determines the layout of the filter values.
    *   **Automatic:** The visualization will automatically determine the best layout based on the available space.
    *   **Force 1 Column:** The values will be displayed in a single vertical column.
    *   **Force 1 Row:** The values will be displayed in a single horizontal row.

*   **Fill setting:** This setting controls the order in which the values are arranged when they wrap.
    *   **Left to right, then top to bottom:** Values will be arranged in rows, filling each row from left to right before moving to the next row.
    *   **Top to bottom, then left to right:** Values will be arranged in columns, filling each column from top to bottom before moving to the next column.

### Behaviour Settings

This section controls how users interact with the filter.

*   **Require ctrl for select multiple. (qlikview):**
    *   When checked, users must hold down the `Ctrl` key to select multiple values. This mimics the behavior of QlikView.
    *   When unchecked, users can select multiple values without holding down any key.

### Custom CSS

This section allows for advanced customization of the visualization's appearance. See the [[Custom-CSS-Examples|Custom CSS Examples]] page for more details.

*   **Add CSS Rules:** You can enter custom CSS rules here to override the default styles of the visualization. This allows for a high degree of customization to match the look and feel of your dashboard. For example, to change the background color of the selected items, you could add:
    ```css
    .selectable.selected {
        background-color: #cce5ff;
    }
    ```