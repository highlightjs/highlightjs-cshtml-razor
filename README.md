# CSHTML Razor - a language grammar for [highlight.js](https://highlightjs.org/)

![version](https://badgen.net/npm/v/highlightjs-cshtml-razor) ![license](https://badgen.net/badge/license/CC0%201.0/blue)
![install size](https://badgen.net/packagephobia/install/highlightjs-cshtml-razor) ![minified size](https://badgen.net/bundlephobia/min/highlightjs-cshtml-razor)

CSHTML is a markup language created by Microsoft for ASP.NET MVC, ASP.NET Core and Blazor applications. It allows to create markup containing both C# and HTML code.

For more about the CSHTML Razor syntax here: https://docs.microsoft.com/en-us/aspnet/core/mvc/views/razor.

## Usage

### In a browser

Load a Highlight.js theme, then load Highlight.js before the Razor grammar.
The grammar registers itself. Use `language-cshtml-razor` on the code block
and escape HTML tags in the Razor source so they appear as code.

```html
<link rel="stylesheet" href="https://unpkg.com/@highlightjs/cdn-assets@11.13.0/styles/default.min.css">

<pre><code class="language-cshtml-razor">&lt;p&gt;@Model.Title&lt;/p&gt;</code></pre>

<script src="https://unpkg.com/@highlightjs/cdn-assets@11.13.0/highlight.min.js"></script>
<script src="https://unpkg.com/highlightjs-cshtml-razor@2.2.0/dist/cshtml-razor.min.js"></script>
<script>
  hljs.highlightAll();
</script>
```

You can also serve the same three files locally.

### In Node.js

```sh
npm install highlight.js@^11 highlightjs-cshtml-razor@^2
```

Register the grammar, then use `highlight()` to get an HTML string.

```js
const hljs = require('highlight.js');
const razor = require('highlightjs-cshtml-razor');

hljs.registerLanguage('cshtml-razor', razor);

const { value } = hljs.highlight('<p>@Model.Title</p>', {
  language: 'cshtml-razor'
});
console.log(value);
```

### License

[![License: CC0-1.0](https://img.shields.io/badge/License-CC0%201.0-lightgrey.svg)](http://creativecommons.org/publicdomain/zero/1.0/)
