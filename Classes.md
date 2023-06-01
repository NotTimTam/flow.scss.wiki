The primary way of using `flow.scss` is [importing](https://github.com/NotTimTam/flow.scss/wiki/Getting-Started#configure-flowscss-in-your-projects) it and accessing provided classes to apply styling to your elements.

Here are those classes:

(note, most classes have shorthand/alternative names that can be utilized)

# Layouts

## Flex

| Class            | Effect                                                      | Alternative class       |
| ---------------- | ----------------------------------------------------------- | ----------------------- |
| `flex`           | Turns an element into a flex-box.                           | NA                      |
| `flex-column`    | Changes the flex direction to `column`                      | `flex column`, `column` |
| `flex-row`       | Changes the flex direction to `row`                         | `flex row`, `row`       |
| `flex-row`       | Changes the flex direction to `row`                         | `flex row`, `row`       |

### Content justification and alignment

| Class                      | Effect                                                           | Alternative class  |
| -------------------------- | ---------------------------------------------------------------- | ------------------ |
| `justify-content-start`    | Justifies `flex-box` content to the start of the box.            | `justify-start`    |
| `justify-content-end`      | Justifies `flex-box` content to the end of the box.              | `justify-end`      |
| `justify-content-center`   | Justifies `flex-box` content to the center of the box.           | `justify-center`   |
| `justify-content-baseline` | Justifies `flex-box` content to the baseline of the box.         | `justify-baseline` |
| `justify-content-between`  | Spaces `flex-box` content to leave maximum whitespace.           | `justify-between`  |
| `justify-content-around`   | Spaces `flex-box` content evenly with a half-space between them. | `justify-around`   |
| `justify-content-evenly`   | Spaces `flex-box` content evenly.                                | `justify-evenly`   |
| `justify-content-stretch`  | Stretches `flex-box` content to fill the box.                    | `justify-stretch`  |
| `align-content-start`      | Aligns `flex-box` content to the start of the box.               | `align-start`      |
| `align-content-end`        | Aligns `flex-box` content to the end of the box.                 | `align-end`        |
| `align-content-center`     | Aligns `flex-box` content to the center of the box.              | `align-center`     |
| `align-content-baseline`   | Aligns `flex-box` content to the baseline of the box.            | `align-baseline`   |
| `align-content-stretch`    | Stretches `flex-box` content to fill the box.                    | `align-stretch`    |

### Content flow control

| Class          | Effect                                                                      |
| -------------- | --------------------------------------------------------------------------- |
| `wrap`         | Causes `flex-box` content to wrap within its parent instead of overflowing. |
| `nowrap`       | Stops `flex-box` content from wrapping within its parent.                   |
| `wrap-reverse` | Wraps `flex-box` content in the opposite direction within its parent.       |

### Individual content alignment

Individual `flex-box` children can align themselves differently from their siblings.

| Class                 | Effect                                                               |
| --------------------- | -------------------------------------------------------------------- |
| `align-self-start`    | Aligns an element to the start of its parent `flex-box`.             |
| `align-self-end`      | Aligns an element to the end of its parent `flex-box`.               |
| `align-self-center`   | Aligns an element to the center of its parent `flex-box`.            |
| `align-self-stretch`  | Stretches an element to fill its parent `flex-box`'s alignment axis. |
| `align-self-baseline` | Aligns an element to the baseline of its parent `flex-box`.          |

### Container space assignment

| Class    | Effect                                                                               |
| -------- | ------------------------------------------------------------------------------------ |
| `grow`   | Causes an element to fill the remaining whitespace in its parent `flex-box`.         |
| `shrink` | Causes an element to take up as little space as it can within its parent `flex-box`. |

# Elements

## Margin, padding, and gap

| Class            | Effect                                                      | Alternative class                        |
| ---------------- | ----------------------------------------------------------- | ---------------------------------------- |
| `margin`         | Applies `1.5rem` of margin to an element.                   | NA                                       |
| `margin-05`      | Applies `0.75rem` of margin to an element.                  | NA                                       |
| `margin-025`     | Applies `0.375rem` of margin to an element.                 | NA                                       |
| `margin-top`     | Applies `1.5rem` of margin to the **top** of an element.    | `margin-t`, `margin-up`, `margin-u`      |
| `margin-right`   | Applies `1.5rem` of margin to the **right** of an element.  | `margin-r`                               |
| `margin-bottom`  | Applies `1.5rem` of margin to the **bottom** of an element. | `margin-b`, `margin-down`, `margin-d`    |
| `margin-left`    | Applies `1.5rem` of margin to the **left** of an element.   | `margin-l`                               |
| `padding`        | Applies `1rem` of padding to an element.                    | NA                                       |
| `padding-05`     | Applies `0.5rem` of padding to an element.                  | NA                                       |
| `padding-025`    | Applies `0.25rem` of padding to an element.                 | NA                                       |
| `padding-top`    | Applies `1rem` of padding to the **top** of an element.     | `padding-t`, `padding-up`, `padding-u`.  |
| `padding-right`  | Applies `1rem` of padding to the **right** of an element.   | `padding-r`                              |
| `padding-bottom` | Applies `1rem` of padding to the **bottom** of an element.  | `padding-b`, `padding-down`, `padding-d` |
| `padding-left`   | Applies `1rem` of padding to the **left** of an element.    | `padding-l`                              |
| `gap`            | Applies `0.5rem` of gap to an element.                      | NA                                       |
| `gap-05`         | Applies `0.25rem` of gap to an element.                     | NA                                       |
| `gap-025`        | Applies `0.125rem` of gap to an element.                    | NA                                       |
| `gap-2`          | Applies `1rem` of gap to an element.                        | NA                                       |
| `gap-4`          | Applies `2rem` of gap to an element.                        | NA                                       |