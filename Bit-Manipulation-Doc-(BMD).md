BMD is a markup language.
It consists of only a small amount of elements:

1. Plain text, where empty lines separate paragraphs.
2. `/* block comments */` and `// line comments`
4. `\directives`, `\directives{...}` and `\directives[a = ..., b = ...]{...}`

BMD largely translates 1:1 into HTML, although it is more convenient to write.
For example, BMD translates into HTML as follows:
```tex
Hello, \i{world}!

Second paragraph.
```
```html
<p>Hello, <i>world</i>!</p>
<p>Second paragraph</p>
```

You should be able to get up and running with writing BMD files within a few minutes.
Just take a look at existing examples in this repository and see the reference below.

## BMD Features

### Comments

Comments can be defined C-style:
- `// line comments`, ending with the line
- `/* block comments */`, possibly spanning multiple lines

### Headings

Headings can be defined using `\h1`, `\h2`, `h3`, `\h4`, `\h5`, and `\h6`, where `\h1` is the
top-level heading, only to be used once on the page.

A typical structure would look like:
```tex
\h1{Title}

Introduction ...

\h2{Subtitle}

Stuff ...
```

### Paragraphs

An empty line between prose implicitly splits paragraphs.
For example:
```tex
Paragraph A.

Paragraph B.
```
Translates into
```html
<p>Paragraph A.</p>
<p>Paragraph B.</p>
```

The contents of certain elements are exempt from this; for example, code blocks, block quotes,
and other blocks are always one paragraph.

### Text style

| BMD | HTML | Meaning |
| --- | ------- | ----- |
| `\i{text}` | `<i>text</i>` | `text` is emphasized, i.e. *italic*
| `\b{text}` | `<b>text</b>` | `text` is **bold**
| `\u{text}` | `<u>text</u>` | `text` is <u>underlined</u>
| `\s{text}` | `<s>text</s>` | `text` is ~~strikethrough~~
| `\sub{text}` | `<sub>text</sub>` | `text` is <sub>subscript</sub>
| `\sup{text}` | `<sup>text</sup>` | `text` is <sup>superscript</sup>
| `\kbd{text}` | `<kbd>text</kbd>` | `text` is a <kbd>key</kbd>
| `\tt{text}` | `<code>text</code>` | `text` is `code` without any highlighting (simply teletype font)
| `\c[lang=bms]{text}` | `<code><c-idn>text</c-idn></code>` | `text` is `code` with `bms` highlighting

Note: `\c{text}` is equivalent to `\c[lang=bms]{text}`.
      Language attributes are only necessary to change syntax highlighting.

### Text color

It is possible to color text to a limited extent.
Colors must first be defined in the document using `\defcolor[id=..., color=#ff0000]`.
The `\defcolor` element has the following attributes:
- `color` is a CSS color which sets the color for light themes and dark themes
- `id` is the color identifier, with which the color is referenced later
- `dark` is an optional attribute which sets the color for dark themes

Text can be given color using defined colors.
For example, `\color[id=red]{text}` makes `text` red, if `red` was previously defined.

### Lists

Lists can be defined as follows:
```tex
\ol{
    \item{first}
    \item{second}
    \item{third}
}
\ul{
    \item{a}
    \item{b}
    \item{c}
}
```
This translates into
```html
<ol>
    <li>first</li>
    <li>second</li>
    <li>third</li>
</ol>
<ul>
    <li>a</li>
    <li>b</li>
    <li>c</li>
</ul>
```
A `\ol` or `\ul` directive can only contain `\item`, `\enum`, or `\list` directives.

### Code blocks

Code can be nested inside documents using:
```tex
\codeblock[lang=bms]{
function identity(x: Uint(N)) -> Uint(N)
{
    // basic test program
    return x;
}
}
```

`\block`s have the following attributes:

- `lang` specifies the language for syntax highlighting.
   If none, the block is highlighted as `bms`.
   This must currently be one of: `bms`, `text`, `c`, `cpp`, `c++`, `rust`, `asm`

Syntax highlighting is all done in BMD, not in the front-end.
The support for anything but BMS is limited to tokenizer-based highlighting.
Keywords and special characters are recognized, but not much more.

### Math

Math formulas can be nested with `\math` through MathJax and use TeX syntax:
```tex
\math{\sum_{n=0}^N{n}}
```

### Block-Quotes

Block-quotes can be nested similar to code blocks:
```tex
\quote[src=...]{
    This is a quote.
}
```
The `src` attribute is optional and refers to the source of the quote, defined by a `\src` element.

### References

Other sections in the document and external sources can be referenced using `\ref[id=...]`,
or `\ref[id=...]{text}` where `text` turns into a masked link.

For each reference, you must create a source with `\src` somewhere in the document:
```tex
\src[
    id = source_id,
    ref = "https://example.com",
    title = "Title of the source",
    author = "Example Author",
]
```
Only the `id` and `ref` attribute are mandatory.


### HTML passthrough

If the native features are not sufficient, HTML can also be generated with `\html_` elements:
```tex
\html_div[id=test]{
    Text.
}
```
Translates into
```html
<div id="test">
    Text.
</div>
```