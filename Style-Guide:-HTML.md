### Formatting
##### Spacing
Use soft-tabs with a two space indent. Spaces are the only way to guarantee code renders the same in any person’s environment.

#####Text
Paragraphs of text should always be placed in a `<p>` tag. Never use multiple `<br>` tags.

#####Lists
Items in list form should always be in `<ul>`, `<ol>`, or `<dl>`. Never use a set of `<div>` or `<p>`.

#####Inputs
Every form input that has text attached should utilize a <label> tag. Especially radio or checkbox elements.

#####Quotes
Even though quotes around attributes is optional, always put quotes around attributes for readability.

#####Comments
Avoid writing closing tag comments, like `<!-- /.element -->`. This just adds to page load time. Plus, most editors have indentation guides and open-close tag highlighting.

#####Trailing Slashes
Avoid trailing slashes in self-closing elements. For example, `<br>`, `<hr>`, `<img>`, and `<input>`.

#####Trailing Whitespace

Trailing white spaces are unnecessary and can complicate diffs.
```html
<!-- Not recommended -->
<p>What?_

<!-- Recommended -->
<p>Yes please.
```

#####TabIndex
Don’t set tabindex manually—rely on the browser to set the order.

#####Capitalization
All code has to be lowercase: This applies to HTML element names, attributes, attribute values (unless text/CDATA), CSS selectors, properties, and property values (with the exception of strings).
```html
<!-- Not recommended -->
<A HREF="/">Home</A>

<!-- Recommended -->
<img src="google.png" alt="Google">

/* Not recommended */
color: #E5E5E5;

/* Recommended */
color: #e5e5e5;
```
##### Encoding
* Use UTF-8. Make sure your editor uses UTF-8 as character encoding, without a byte order mark.
* Specify the encoding in HTML templates and documents via `<meta charset="utf-8">`. Do not specify the encoding of style sheets as these assume UTF-8. 






### Protocol

Omit the protocol portion (http:, https:) from URLs pointing to images and other media files, style sheets, and scripts unless the respective files are not available over both protocols.

```html
<!-- Not recommended -->
<script src="http://www.google.com/js/gweb/analytics/autotrack.js"></script>

<!-- Recommended -->
<script src="//www.google.com/js/gweb/analytics/autotrack.js"></script>
```