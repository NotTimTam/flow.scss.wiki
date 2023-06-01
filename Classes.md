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

| Class                      | Effect                                                           | Alternative class             |
| -------------------------- | ---------------------------------------------------------------- | ----------------------------- |
| `justify-content-start`    | Justifies `flex-box` content to the start of the box.            | `justify-start`               |
| `justify-content-end`      | Justifies `flex-box` content to the end of the box.              | `justify-end`                 |
| `justify-content-center`   | Justifies `flex-box` content to the center of the box.           | `justify-center`              |
| `justify-content-baseline` | Justifies `flex-box` content to the baseline of the box.         | `justify-baseline`            |
| `justify-content-between`  | Spaces `flex-box` content to leave maximum whitespace.           | `justify-between`             |
| `justify-content-around`   | Spaces `flex-box` content evenly with a half-space between them. | `justify-around`              |




.justify-content-around,
.justify-around {
	justify-content: space-around;
}

.justify-content-evenly,
.justify-evenly {
	justify-content: space-evenly;
}

.justify-content-stretch,
.justify-stretch {
	justify-content: stretch;
}

// Content alignment.
.align-content-start,
.align-start {
	align-items: flex-start;
}

.align-content-end,
.align-end {
	align-items: flex-end;
}

.align-content-center,
.align-center {
	align-items: center;
}

.align-content-baseline,
.align-baseline {
	align-items: baseline;
}

.align-content-stretch,
.align-stretch {
	align-items: stretch;
}

// Wrapping content.
.wrap {
	flex-wrap: wrap;
}
.nowrap {
	flex-wrap: nowrap;
}
.wrap-reverse {
	flex-wrap: wrap-reverse;
}

// Self alignement.
.align-self-start {
	align-self: flex-start;
}
.align-self-end {
	align-self: flex-end;
}
.align-self-center {
	align-self: center;
}
.align-self-stretch {
	align-self: stretch;
}
.align-self-baseline {
	align-self: baseline;
}

// Spacial awareness.
.grow {
	flex-grow: 2;
}
.shrink {
	flex-shrink: 2;
}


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