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

####Class Name Style

Use class names that are as short as possible but as long as necessary.
Try to convey what an ID or class is about while being as brief as possible.

Using class names this way contributes to acceptable levels of understandability and code efficiency.

    /* Not recommended */
    .navigation {}
    .atr {}

    /* Recommended */
    .nav {}
    .author {}

####Type Selectors

Avoid qualifying class names with type selectors.
Unless necessary (for example with helper classes), do not use element names in conjunction with classes.

Avoiding unnecessary ancestor selectors is useful for performance reasons.

    /* Not recommended */
    ul.example {}
    div.error {}

    /* Recommended */
    .example {}
    .error {}

####Shorthand Properties

Use shorthand properties where possible.
CSS offers a variety of shorthand properties (like font) that should be used whenever possible, even in cases where only one value is explicitly set.

Using shorthand properties is useful for code efficiency and understandability.

    /* Not recommended */
    border-top-style: none;
    font-family: palatino, georgia, serif;
    font-size: 100%;
    line-height: 1.6;
    padding-bottom: 2em;
    padding-left: 1em;
    padding-right: 1em;
    padding-top: 0;

    /* Recommended */
    border-top: 0;
    font: 100%/1.6 palatino, georgia, serif;
    padding: 0 1em 2em;

####0 and Units

Omit unit specification after “0” values.
Do not use units after 0 values unless they are required.

    margin: 0;
    padding: 0;

####Leading 0s

Omit leading “0”s in values.
Do not use put 0s in front of values or lengths between -1 and 1.

    font-size: .8em;

####Hexadecimal Notation

Use 3 character hexadecimal notation where possible.
For color values that permit it, 3 character hexadecimal notation is shorter and more succinct.

    /* Not recommended */
    color: #eebbcc;

    /* Recommended */
    color: #ebc;

####Prefixes

Prefix selectors with an application-specific prefix (optional).
In large projects as well as for code that gets embedded in other projects or on external sites use prefixes (as namespaces) for ID and class names. Use short, unique identifiers followed by a dash.

Using namespaces helps preventing naming conflicts and can make maintenance easier, for example in search and replace operations.

    .adw-help {} /* AdWords */
    .maia-note {} /* Maia */

####Class Name Delimiters

Separate words in class names by a hyphen.
Do not concatenate words and abbreviations in selectors by any characters (including none at all) other than hyphens, in order to improve understanding and scannability.

    /* Not recommended: does not separate the words “demo” and “image” */
    .demoimage {}

    /* Not recommended: uses underscore instead of hyphen */
    .error_status {}
    /* Recommended */
    .video {}
    .ads-sample {}

####Hacks

Avoid user agent detection as well as CSS “hacks”—try a different approach first.
It’s tempting to address styling differences over user agent detection or special CSS filters, workarounds, and hacks. Both approaches should be considered last resort in order to achieve and maintain an efficient and manageable code base. Put another way, giving detection and hacks a free pass will hurt projects in the long run as projects tend to take the way of least resistance. That is, allowing and making it easy to use detection and hacks means using detection and hacks more frequently—and more frequently is too frequently.

### CSS Formatting Rules
#####Declaration Order

Alphabetize declarations.
Put declarations in alphabetical order in order to achieve consistent code in a way that is easy to remember and maintain.

Ignore vendor-specific prefixes for sorting purposes. However, multiple vendor-specific prefixes for a certain CSS property should be kept sorted (e.g. -moz prefix comes before -webkit).

    background: fuchsia;
    border: 1px solid;
    -moz-border-radius: 4px;
    -webkit-border-radius: 4px;
    border-radius: 4px;
    color: black;
    text-align: center;
    text-indent: 2em;

#####Block Content Indentation

Indent all block content.
Indent all block content, that is rules within rules as well as declarations, so to reflect hierarchy and improve understanding.

    @media screen, projection {

      html {
        background: #fff;
        color: #444;
      }

    }

#####Declaration Stops

Use a semicolon after every declaration.
End every declaration with a semicolon for consistency and extensibility reasons.

    /* Not recommended */
    .test {
      display: block;
      height: 100px
    }

    /* Recommended */
    .test {
      display: block;
      height: 100px;
    }

#####Property Name Stops

Use a space after a property name’s colon.
Always use a single space between property and value (but no space between property and colon) for consistency reasons.

    /* Not recommended */
    h3 {
      font-weight:bold;
    }

    /* Recommended */
    h3 {
      font-weight: bold;
    }

#####Declaration Block Separation

Use a space between the last selector and the declaration block.
Always use a single space between the last selector and the opening brace that begins the declaration block.

The opening brace should be on the same line as the last selector in a given rule.

    /* Not recommended: missing space */
    .video{
      margin-top: 1em;
    }

    /* Not recommended: unnecessary line break */
    .video
    {
      margin-top: 1em;
    }

    /* Recommended */
    .video {
      margin-top: 1em;
    }

#####Selector and Declaration Separation

Separate selectors and declarations by new lines.
Always start a new line for each selector and declaration.

    /* Not recommended */
    a:focus, a:active {
      position: relative; top: 1px;
    }

    /* Recommended */
    h1,
    h2,
    h3 {
      font-weight: normal;
      line-height: 1.2;
    }

#####Rule Separation

Separate rules by new lines.
Always put a blank line (two line breaks) between rules.

    html {
      background: #fff;
    }

    body {
      margin: auto;
      width: 50%;
    }

#####CSS Quotation Marks

Use single quotation marks for attribute selectors and property values.
Use single ('') rather than double ("") quotation marks for attribute selectors or property values. Do not use quotation marks in URI values (url()).

Exception: If you do need to use the @charset rule, use double quotation marks—single quotation marks are not permitted.

    /* Not recommended */
    @import url("//www.google.com/css/maia.css");

    html {
      font-family: "open sans", arial, sans-serif;
    }

    /* Recommended */
    @import url(//www.google.com/css/maia.css);

    html {
      font-family: 'open sans', arial, sans-serif;
    }

###Sass Formatting
#####List @extend(s) First
Always place @extend statements on the first lines of a declaration block.

    .weather {
      @extend %module; 
      ...
    }

#####List @include(s) Next
Where possible, group @include statements at the top of a declaration block, after any @extend statements.

    .weather {
      @extend %module; 
      @include transition(all 0.3s ease-out);
      ...
    }

#####List "Regular" Styles Next
Adding our regular styles after the @extends and @includes allows us to properly override those properties, if needed.

    .weather {
      @extend %module;
      @include transition(all 0.3s ease-out);
      background: LightCyan;
      ...
    }

#####Nested Pseudo Classes and Pseudo Elements Next
Pseudo elements and pseudo classes directly related to the element itself so, for that reason, we nest them first before other selectors. 

    .weather {
      @extend %module;
      @include transition(all 0.3s ease-out);
      background: LightCyan;

          &:hover {
             background: DarkCyan;
          }

          &::before {
            content: "";
            display: block;
          }
      ...
    }

#####Never Write Vendor Prefixes
Vendor prefixes are a time-sensitive thing. As browsers update over time, the need for them will fall away.

Alternatively, you can use @mixins provided by libraries like Compass and Bourbon. Or roll your own. Although using @mixins for vendor prefixes is still less convenient than Autoprefixer and still requires some maintenance, it still beats having to write things out manually.

#####Maximum Nesting: Three Levels Deep
Chances are, if you're deeper than that, you're writing a crappy selector. Crappy in that it's too reliant on HTML structure (fragile), overly specific (too powerful), and not very reusable (not useful). It's also on the edge of being difficult to understand.


    .weather {
      .cities {
        li {
          // no more!
        }
      }
    }
  
#####Global and Section-Specific Sass Files Are just Table of Contents
In other words, no styles directly in them. Force yourself to keep all styles organized into component parts.

#####List Vendor/Global Dependencies First, Then Author Dependencies, Then Patterns, Then Parts
It ends up being an easy to understand table of contents:

    /* Vendor Dependencies */
    @import "compass";

    /* Authored Dependencies */
    @import "global/colors";
    @import "global/mixins";

    /* Patterns */
    @import "global/tabs";
    @import "global/modals";

    /* Sections */
    @import "global/header";
    @import "global/footer";

The dependencies like Compass, colors, and mixins generate no compiled CSS at all, they are purely code dependencies. Listing the patterns next means that more specific "parts", which come after, have the power to override patterns without having a specificity war.

#####Break Into As Many Small Files As Makes Sense
There is no penalty to splitting into many small files. Do it as much as feels good to the project. I know I find it easier to jump to small specific files and navigate through them than fewer/larger ones.

    @import "global/header/header/";
    @import "global/header/logo/";
    @import "global/header/dropdowns/";
    @import "global/header/nav/";
    @import "global/header/really-specific-thingy/";

#####Locally, Compile with Source Maps
In development, it probably doesn't matter which format you compile your Sass in (e.g. expanded, compressed, etc) locally as long as you are producing source maps.

    $ sass sass/screen.scss:stylesheets/screen.css --sourcemap

#####In Deployment, Compile Compressed
Live websites should only ever have compressed CSS. And gzipped with far-our expires headers to boot.

#####Be Generous With Comments
It is rare to regret leaving a comment in code. It is either helpful or easily ignorable. Comments get stripped when compiling to compressed code, so there is no cost.

    .overlay {
      // modals are 6000, saving messages are 5500, header is 2000
      z-index: 5000; 
    }

#####Variablize All Colors
Except perhaps white and black. Chances are a color isn't one-off, and even if you think it is, once it's in a variable you might see uses for it elsewhere. Variations on that color can often be handled by the Sass color functions like lighten() and darken() - which make updating colors easier (change in one place, whole color scheme updates).

#####Nest and Name Your Media Queries
The ability to nest media queries in Sass means 1) you don't have to re-write the selector somewhere else which can be error prone 2) the rules that you are overriding are very clear and obvious, which is usually not the case when they are at the bottom of your CSS or in a different file.

Media Queries using @media or @include should be the last set of styles for each particular element.

    .sidebar {
        @extend %module;
        @include transition(all 0.3s ease-out);  
        width: 100%;
          
        @include breakpoint(medium) {
            float: right;          
            width: 33.33%;
        }
    }