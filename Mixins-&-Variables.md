While the primary way of using `flow.scss` is importing it into your content environment and accessing provided classes to apply styling to your elements, you can also [import](https://github.com/NotTimTam/flow.scss/wiki/Getting-Started#configure-flowscss-in-your-projects) `flow.scss` into your SCSS styling environment and take advantage of its mixins and variables.

# Variables
```scss
/*
Box
flow.scss's box sizing system isn't strict. If you feel your box needs more padding, using the $margin
value for your padding is always an option!
*/

$margin: 1.5rem;
$padding: 1rem;
$gap: 0.5rem;

/*
Transitions and Animation
*/

// Transitions with different properties.
$transition-property-all: all;
$transition-property-rect: width, height, left, right, top, bottom, min-width,
	min-height, max-width, max-height;
$transition-property-transform: transform, z-index;
$transition-property-box: margin, padding, gap, border;
$transition-property-colors: color, background;

// Transitions at different speeds.
$transition-speed: 0.15s;
$transition-speed-slow: 0.3s;
$transition-speed-fast: 0.1s;

/*
Responsiveness
*/
$mobile-s: 320px;
$mobile-m: 375px;
$mobile-l: 425px;
$mobile: 425px;
$tablet: 768px;
$laptop: 1024px;
$laptop-l: 1440px;
$desktop: 2560px;
$ultra-4k: 3840px;
```

# Mixins

```scss
/*
Flexbox
*/
@mixin flex-column {
	display: flex;
	flex-direction: column;
}
@mixin flex-row {
	display: flex;
	flex-direction: row;
}

/*
Transitions and Animations
*/
@mixin transition(
	$property: $transition-property-all,
	$speed: $transition-speed,
	$timing: ease
) {
	transition: $property $speed $timing;
}

/*
Content
*/
@mixin header {
	&:is(h1) {
		font-size: 40px;
		font-weight: 700;

		@media (max-width: $mobile-l) {
			font-size: 32px;
		}
	}

	&:is(h2) {
		font-size: 24px;
		font-weight: 600;
	}

	&:is(h3) {
		font-size: 18.72px;
		font-weight: 500;
	}

	&:is(h4),
	&:is(h5),
	&:is(h6) {
		font-size: 16px;
		font-weight: 500;
	}

	&:is(h5) {
		opacity: 0.95;
	}

	&:is(h6) {
		opacity: 0.75;
	}
}
```