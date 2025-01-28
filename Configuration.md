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
        colors.AddPalette("secondary", palette =>
        {
            palette[100] = "#f0f9ff";
            palette[200] = "#e0f2fe";
        });
    })
    .Build(); // Validate and build the options
```

### Spacing

### Sizing

### Fonts

### Colors

## Validation
Crosswind performs validation when you call the `Build()` method. This ensures:

- All keys are valid CSS class names.
- Values match the expected types (e.g., integers for spacing and sizing, strings for fonts and colors).

## Best practices

- **Use consistent naming:** Follow logical and consistent naming for keys (e.g., "sm", "md", "lg" for sizes).
- **Define palettes thoughtfully:** Use nested palettes for colors that require shades (e.g., 100, 200, etc.).
- **Overwriting default values:** Ensure that you're not unintentionally overriding defaults by re-using their keys.