The primary way of using `flow.scss` is [importing](https://github.com/NotTimTam/flow.scss/wiki/Getting-Started#configure-flowscss-in-your-projects) it and accessing provided classes to apply styling to your elements.

Here are those classes:

(note, most classes have shorthand/alternative names that can be utilized)

# Layouts

# Elements
| class        | effect                                                   | alternative                         |
| ------------ | -------------------------------------------------------- | ----------------------------------- |
| `margin`     | Applies `1.5rem` of margin to an element.                | NA                                  |
| `margin-05`  | Applies `0.75rem` of margin to an element.               | NA                                  |
| `margin-025` | Applies `0.375rem` of margin to an element.              | NA                                  |
| `margin-top` | Applies `1.5rem` of margin to the **top** of an element. | `margin-t`, `margin-up`, `margin-u` |

.margin-top,
.margin-t,
.margin-up,
.margin-u {
	margin-top: $margin;
}
.margin-right,
.margin-r {
	margin-right: $margin;
}
.margin-bottom,
.margin-b,
.margin-down,
.margin-d {
	margin-bottom: $margin;
}
.margin-left,
.margin-l {
	margin-left: $margin;
}

// Padding
.padding {
	padding: $padding;
}
.padding-05 {
	padding: calc($padding / 2);
}
.padding-025 {
	padding: calc($padding / 4);
}
.padding-top,
.padding-t,
.padding-up,
.padding-u {
	padding-top: $padding;
}
.padding-right,
.padding-r {
	padding-right: $padding;
}
.padding-bottom,
.padding-b,
.padding-down,
.padding-d {
	padding-bottom: $padding;
}
.padding-left,
.padding-l {
	padding-left: $padding;
}

// Gap
.gap {
	gap: $gap;
}
.gap-05 {
	gap: calc($gap / 2);
}
.gap-025 {
	gap: calc($gap / 4);
}
.gap-2 {
	gap: calc($gap * 2);
}
.gap-4 {
	gap: calc($gap * 4);
}