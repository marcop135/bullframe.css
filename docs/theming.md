# Theming

Pick a theme by loading one build, then adjust it by overriding `--bf-*` tokens. No rebuild is needed.

## Theme builds

### Light (default)

<!-- sri:cdn-light:start -->

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bullframe.css@7.1.0/dist/css/bullframe.min.css" integrity="sha384-U1jYgQ3NTTxnxNfQYRltyCrgfV/O8FWAv7fDzefHwb5H+tb3vYghg0ZmbZlgW+ax" crossorigin="anonymous" />
```

<!-- sri:cdn-light:end -->

### Always dark

<!-- sri:cdn-dark:start -->

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bullframe.css@7.1.0/dist/css/bullframe-dark.min.css" integrity="sha384-Iv+RzXkmYq6Oto0rKeVH3BJQ/X4Ma0dSk3p/F/efIUjJJJHIUJQ8cGBczzJA2IFI" crossorigin="anonymous" />
```

<!-- sri:cdn-dark:end -->

### System default

Follows the operating system setting through `prefers-color-scheme`:

<!-- sri:cdn-system:start -->

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bullframe.css@7.1.0/dist/css/bullframe-system-default.min.css" integrity="sha384-CsFJFhSy5c8HgTPvG0myrj+0QHsgBHQODH8AU0okduGLWxW9vmoCCek2xdanmMvd" crossorigin="anonymous" />
```

<!-- sri:cdn-system:end -->

See [Dark mode](/theming/dark-mode) for a manual toggle.

## Classless builds

The same three themes as element styles only, with no `.bf-*` classes:

- `bullframe-classless.css`
- `bullframe-classless-dark.css`
- `bullframe-classless-system-default.css`

For skip links and other `.bf-*` helpers, use a class-based build or add `bullframe-utilities.css` after the classless file.

## Tokens

To change colors, spacing, or type, see [Customization](/theming/customization). The full token list is in [CSS variables](/variables).
