### CSS Style Rules
#####CSS Validity
Use valid CSS where possible.
Unless dealing with CSS validator bugs or requiring proprietary syntax, use valid CSS code.

Use tools such as the [W3C CSS validator](http://jigsaw.w3.org/css-validator/) to test.

Using valid CSS is a measurable baseline quality attribute that allows to spot CSS code that may not have any effect and can be removed, and that ensures proper CSS usage.

#####Class Naming
Use meaningful or generic class names. We do not use IDs in our CSS.
Instead of presentational or cryptic names, always use class names that reflect the purpose of the element in question, or that are otherwise generic.

Names that are specific and reflect the purpose of the element should be preferred as these are most understandable and the least likely to change.

Generic names are simply a fallback for elements that have no particular or no meaning different from their siblings. They are typically needed as “helpers.”

Using functional or generic names reduces the probability of unnecessary document or template changes.

    /* Not recommended: meaningless */
    .yee-1901 {}

    /* Not recommended: presentational */
    .button-green {}
    .clear {}

    /* Recommended: specific */
    .gallery {}
    .login {}
    .video {}

    /* Recommended: generic */
    .aux {}
    .alt {}