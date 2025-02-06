Crosswind provides a flexible and robust API for configuring its options, allowing you to define custom values for spacing, sizing, fonts, and colors. Outlined below is how to properly configure Crosswind, including examples for each type of configuration, best practices, and common pitfalls to avoid. Crosswind uses a **builder pattern** to guide you through configuring its options. This ensures that your configuration adheres to a schema and minimizes errors. The builder enforces validation and provides a fluent API for defining custom values.

The configurable categories include:

- **Spacing**: Used for margins, paddings, etc.
- **Sizing**: Defines standard size values.
- **Fonts**: Specifies font families.
- **Colors**: Allows defining custom colors or entire custom color palettes.

## Getting Started

To configure Crosswind, use the `CrosswindOptionsBuilder`. Here's a basic example:

```csharp
var options = new CrosswindOptionsBuilder()
    .AddSpacing(spacing =>
    {
        spacing.AddCustom("1", 4);
        spacing.AddCustom("2", 8);
    })
    .AddColors(colors =>
    {
        colors.AddCustom("primary", "#3498db");
        colors.AddPalette("tahiti", palette =>
        {
           palette.AddShade(100, "#cffafe");
           palette.AddShade(200, "#a5f3fc");
           palette.AddShade(300, "#67e8f9");
           palette.AddShade(400, "#22d3ee");
           palette.AddShade(500, "#06b6d4");
           palette.AddShade(600, "#0891b2");
           palette.AddShade(700, "#0e7490");
           palette.AddShade(800, "#155e75");
           palette.AddShade(900, "#164e63");
       });
    })
    .Build(); // Validate and build the options
```

### Spacing
Spacing options define margin and padding classes, like `p-<number>`, using a default 4-point grid system. By default, `<number>` ranges from 1 to 8, each representing multiples of 4. You can override these defaults with new values or expand the range by adding additional values as needed.

```csharp
var options = new CrosswindOptionsBuilder()
    .AddSpacing(spacing =>
    {
        spacing.AddCustom("1", 5);  // Overrides the default spacing value of 4 for '1' with 5
        spacing.AddCustom("9", 36);  // Adds a new custom spacing value of 36 for '9'
    })
    .Build();
```

This would result in the following CSS being generated:

```css
.p-9 { padding: 36; }
.py-9 { padding-top: 36; padding-bottom: 36; }
.pt-9 { padding-top: 36; }
.pb-9 { padding-bottom: 36; }
.px-9 { padding-left: 36; padding-right: 36; }
.pl-9 { padding-left: 36; }
.pr-9 { padding-right: 36; }
.m-9 { margin: 36; }
.my-9 { margin-top: 36; margin-bottom: 36; }
.mt-9 { margin-top: 36; }
.mb-9 { margin-bottom: 36; }
.mx-9 { margin-left: 36; margin-right: 36; }
.ml-9 { margin-left: 36; }
.mr-9 { margin-right: 36; }
.size-9 { width: 36; height: 36; }
.w-9 { width: 36; }
.h-9 { height: 36; }
.max-w-9 { max-width: 36; }
.min-w-9 { min-width: 36; }
.max-h-9 { max-height: 36; }
.min-h-9 { min-height: 36; }
.gap-9 { column-gap: 0; row-gap: 0; }
.gap-x-9 { row-gap: 0; }
.gap-y-9 { column-gap: 0; }

/* Additional spacing options follow the same pattern */
```

### Sizing

Sizing options define various classes, like `text-<size>`, to provide consistent scaling. By default, <size> includes predefined options like `xs`, `sm`, `md`, `lg`, `xl`, and beyond (up to `6xl`), each representing specific dp values. You can override these defaults with custom sizes or expand the set by adding additional size options to fit your design needs.

```csharp
var options = new CrosswindOptionsBuilder()
    .AddSizing(sizing =>
    {
        sizing.AddCustom("xl", 78);  // Overrides the default spacing value of 'xl' with 78
        sizing.AddCustom("2xs", 4);  // Adds a new custom spacing value of 4 for '2xs'
    })
    .Build();
```

This would result in the following CSS being generated:

```css
.text-xl { font-size: 78; }
.text-2xs { font-size: 4; }
```

### Fonts

Crosswind allows you to define custom font families to ensure consistent typography across your project. By default, it includes `sans-serif`, `serif`, and `monospace` families, but you can override or extend these as needed.

```csharp
var options = new CrosswindOptionsBuilder()
    .AddFonts(fonts =>
    {
        fonts.AddCustom("sans-serif", "Inter"); // Override
        fonts.AddCustom("custom", "Merriweather"); // New value
    })
    .Build();
```

This would result in the following CSS being generated:

```css
.font-sans-serif { font-family: 'Inter'; }
.font-custom{ font-family: 'Merriweather'; }
```

### Colors

Crosswind allows you to define custom colors, either as standalone values or as part of a structured color palette. This enables you to maintain a consistent design system while allowing full customization of colors.

```csharp
var options = new CrosswindOptionsBuilder()
    .AddColors(colors =>
    {
        colors.AddCustom("brand-primary", "#1E40AF"); // Single color
        colors.AddPalette("tahiti", palette =>
        {
            palette.AddShade(100, "#cffafe");
            palette.AddShade(200, "#a5f3fc");
            palette.AddShade(300, "#67e8f9");
            palette.AddShade(400, "#22d3ee");
            palette.AddShade(500, "#06b6d4");
            palette.AddShade(600, "#0891b2");
            palette.AddShade(700, "#0e7490");
            palette.AddShade(800, "#155e75");
            palette.AddShade(900, "#164e63");
        });
    })
    .Build();
```

This would result in the following CSS being generated:

```css
.bg-brand-primary { background-color: #1E40AF; }
.text-brand-primary { color: #1E40AF; }
.border-brand-primary { border-color: #1E40AF; }

.bg-tahiti-100 { background-color: #cffafe; }
.text-tahiti-100 { color: #cffafe; }
.border-tahiti-100 { border-color: #cffafe; }

.bg-tahiti-200 { background-color: #a5f3fc; }
.text-tahiti-200 { color: #a5f3fc; }
.border-tahiti-200 { border-color: #a5f3fc; }

/* Additional shades follow the same pattern */
```

## Validation
Crosswind performs validation when you call the `Build()` method. This ensures:

- All keys are valid CSS class names.
- Values match the expected types (e.g., integers for spacing and sizing, strings for fonts and colors).

## Best practices

- **Use consistent naming:** Follow logical and consistent naming for keys (e.g., "sm", "md", "lg" for sizes).
- **Define palettes thoughtfully:** Use nested palettes for colors that require shades (e.g., 100, 200, etc.).
- **Overwriting default values:** Ensure that you're not unintentionally overriding defaults by re-using their keys.