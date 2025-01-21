## Font attribute classes
Add styles like italics to text.

| Class           | Effect                          |
|-----------------|---------------------------------|
| `italic`        | Applies italic font style.      |

## Font type classes
Selects from standard font styles to define the look of your text.

| Class       | Effect                     |
|-------------|----------------------------|
| `font-sans` | Uses a sans-serif font.    |
| `font-serif`| Uses a serif font.         |
| `font-mono` | Uses a monospace font.     |

## Leading classes
Defines the vertical spacing between lines of text.

| Class             | Effect                        |
|-------------------|-------------------------------|
| `leading-none`   | Sets line height to `1.0`.      |
| `leading-tight`  | Sets line height to `1.25`.     |
| `leading-snug`   | Sets line height to `1.375`.    |
| `leading-normal` | Sets line height to `1.5`.      |
| `leading-relaxed`| Sets line height to `1.625`.    |
| `leading-loose`  | Sets line height to `2.0`.      |

## Text alignment classes
Controls the horizontal alignment of text within its container.

| Class          | Effect                               |
|----------------|--------------------------------------|
| `text-left`    | Aligns text to the left.             |
| `text-center`  | Centers text horizontally.           |
| `text-right`   | Aligns text to the right.            |
| `text-justify` | Justifies text, aligning both edges. |

## Text case classes
Changes the case of text to uppercase or lowercase.

| Class        | Effect                      |
|--------------|-----------------------------|
| `uppercase`  | Transforms text to uppercase. |
| `lowercase`  | Transforms text to lowercase. |

## Text decoration classes
Add styles like underlines or strikethroughs to text.

| Class            | Effect                          |
|------------------|---------------------------------|
| `underline`     | Adds an underline decoration.   |
| `line-through`  | Adds a line-through decoration. |

## Text size classes
Adjusts the size of the text to suit your design needs.

| Class       | Effect                   |
|-------------|--------------------------|
| `text-xs`  | Sets font size to `12`.  |
| `text-sm`  | Sets font size to `14`.  |
| `text-md`  | Sets font size to `16`.  |
| `text-lg`  | Sets font size to `18`.  |
| `text-xl`  | Sets font size to `20`.  |
| `text-2xl` | Sets font size to `24`.  |
| `text-3xl` | Sets font size to `30`.  |
| `text-4xl` | Sets font size to `36`.  |
| `text-5xl` | Sets font size to `48`.  |
| `text-6xl` | Sets font size to `64`.  |

## Tracking classes
Fine-tunes the spacing between characters in your text.

| Class               | Effect                         |
|---------------------|--------------------------------|
| `tracking-tighter` | Sets letter spacing to `-0.5`.   |
| `tracking-tight`   | Sets letter spacing to `-0.25`.  |
| `tracking-normal`  | Sets letter spacing to `0`.      |
| `tracking-wide`    | Sets letter spacing to `0.25`.   |
| `tracking-wider`   | Sets letter spacing to `0.5`.    |
| `tracking-widest`  | Sets letter spacing to `1.0`.    |

## Control Compatibility
In a XAML-based framework like .NET MAUI, each control has a well-defined set of properties, which can limit the direct application of shared styles across multiple control types. Unlike HTML, where elements can often inherit styles flexibly, XAML requires a more structured approach due to its reliance on specific `TargetType` bindings. Due to the usage of StyleClass, applying a class to a control will never lead to a runtime exception, but it will just fail silently. This section provides a comprehensive compatibility table outlining which typography classes used in Crosswind are supported by the various controls that exist in .NET MAUI.

|            | `Button` | `Label` | `InputView`* | `Picker`<br/>`DatePicker`<br/>`TimePicker` | `RadioButton` |
|-------------|--------|-------|-------|-------|-------|
| Font attributes | ✅ | ✅ | ✅ | ✅ | ✅ |
| Font type | ✅ | ✅ | ✅ | ✅ | ✅ |
| Leading | ❌ | ✅ | ❌ | ❌ | ❌ |
| Text alignment | ❌ | ✅ | ✅ | ❌ | ❌ |
| Text case | ✅ | ✅ | ✅ | ❌ | ✅ |
| Text decorations | ❌ | ✅ | ❌ | ❌ | ❌ |
| Text size | ✅ | ✅ | ✅ | ✅ | ✅ |
| Tracking | ✅ | ✅ | ✅ | ✅ | ✅ |

*`InputView` covers the `Entry`, `Editor`, and `SearchBar` controls.