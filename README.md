# super-skeleton

A modern, responsive boilerplate for mobile-friendly development. This is a refactored and modernized version of [Skeleton-Sass](https://github.com/WhatsNewSaes/Skeleton-Sass), which itself is a Sass port of [Dave Gamache's Skeleton Framework](http://getskeleton.com).

## What's Modern?

This version has been upgraded to meet modern web development standards:
*   **Dart Sass:** Uses the latest Sass modules (`@use`, `@forward`).
*   **CSS Custom Properties:** Core variables are exposed as CSS variables on `:root`.
*   **PostCSS Pipeline:** Built-in support for Autoprefixer and CSSNano.
*   **Zero Deprecations:** Clean build with no legacy division or color function warnings.

## Getting Started

### Installation

```bash
npm install super-skeleton
```

### Build Process

If you are developing the framework itself:

```bash
npm install
npm run build   # Compiles and minifies to dist/
npm run watch   # Watches for SCSS changes
```

## Usage

### Using the Compiled CSS

Include the compiled CSS in your HTML:

```html
<link rel="stylesheet" href="super-skeleton/dist/skeleton.min.css">
```

### Including and Extending in Sass (Recommended)

To get the most out of `super-skeleton`, you should include it in your Sass pipeline. This allows you to override default variables and utilize the framework's functions. All variables and functions are forwarded through the main entry point, so you only need a single import.

#### 1. Simple Include

```scss
@use "super-skeleton/scss/skeleton" as *;

// All variables are now available
.custom {
  color: $primary-color;
}
```

#### 2. Overriding Variables

Since `super-skeleton` uses `!default` for all its variables, you can easily customize the framework when you include it.

```scss
// your-project.scss

@use "super-skeleton/scss/skeleton" as * with (
  $primary-color: #ff5733,      // Change the primary brand color
  $font-family: "Open Sans",     // Use a different font
  $total-columns: 16            // Change the grid system to 16 columns
);

// You can also access framework functions or variables directly
.custom-box {
  padding: $column-margin;
  background-color: var(--primary-color); // Uses the CSS variable
}
```

## Project Structure

```
super-skeleton/
├── dist/               # Compiled CSS files
├── scss/
│   ├── base/           # Variables, functions, and core styles
│   ├── modules/        # UI components (grid, buttons, forms, etc.)
│   └── skeleton.scss   # Main entry point
├── package.json
└── README.md
```

## Browser Support

*   Chrome (latest)
*   Firefox (latest)
*   Safari (latest)
*   Edge (latest)

## License

Licensed under the [MIT license](LICENSE).

## Acknowledgements

*   [Dave Gamache](https://twitter.com/dhg) for the original Skeleton.
*   [Seth Coelen](http://sethcoelen.com) for the original Skeleton-Sass.
