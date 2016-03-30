This PHP style guide strictly follows the guidelines set by the PHP-FIG [PSR-1](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-1-basic-coding-standard.md) and [PSR-2](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-2-coding-style-guide.md) standards. The style guide will not cover everything within them, so please make sure to read and reference them often.


##### Example
Here is the [example ](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-2-coding-style-guide.md#11-example) provided by the PSR-2 Coding Standard.

This example encompasses some of the rules below as a quick overview:

```php
<?php
namespace Vendor\Package;

use FooInterface;
use BarClass as Bar;
use OtherVendor\OtherPackage\BazClass;

class Foo extends Bar implements FooInterface
{
    /**
     * The sample function compares 
     * the parameters $a & $b and provides
     * an action
     * 
     * @param int $a
     * @param int|null $b
     * @return void
     */
    public function sampleFunction($a, $b = null)
    {
        if ($a === $b) {
            bar();
        } elseif ($a > $b) {
            $foo->bar($arg1);
        } else {
            BazClass::bar($arg2, $arg3);
        }
    }

    /**
     * The bar method does bar things
     */
    final public static function bar()
    {
        // method body
    }
}
```
### Documentation

Documents should include descriptive comments in the form of DocBlocks. DocBlock syntax is similar across languages, but may vary from language to language.

PHP files should use [phpDocumentor](http://www.phpdoc.org/) for syntax reference and documentation generation.

### Formatting

##### Indenting
Code **must** use 4 spaces for indenting, not tabs.

##### Files
* Lines **must** use the Unix LF (linefeed) line ending.
* All PHP files MUST end with a single blank line.
* The closing ?> tag MUST be omitted from files containing only PHP.

##### File Names
* Standard PHP filenames should be lowercase and use hyphens to separate words`some-awesome-file.js`
* PHP Class filenames should match their class names: `SomeClassName.php`

##### Lines
* Lines ***should*** stick to a maximum length of 80 characters; lines exceeding this maximum should be split into multiple subsequent lines of the same maximum length.
* No trailing whitespace at the end of non-blank lines.
* Blank lines may be added to improve readability and to indicate related blocks of code.

##### Naming
* Constants use `ALL_CAPS`
* Variables use `snake_case`
* Global/helper functions use `snake_case`
* PHP Class methods use `camelCase`
* PHP Class names use `StudlyCaps`

##### Testing for or passing True/False

When testing or passing a boolean, `true` or `false` should be explicitly written out. **Never** use `1` for true or `0` for false.

### Alignment & Spacing

Arrays and Objects with more than **one** item must break each item onto a new line indented once
```php
$person = array(
    'first_name' => 'John',
    'last_name' => 'Doe'
);
```

Function or method parameters NOT passed as a variable MUST be broken into new lines indented once
```php
// New Lines
$map = array_map(
    function($p) {
      return $p['first_name'] . ' ' . $p['last_name'];
    },
    $person
);

// Single Line
$closure = function($p) {
    return $p['first_name'] . ' ' . $p['last_name'];
};

$map = array_map($closure, $person);
```
### Strings

* Single-quotes (') are preferred to double-quotes (").
* String concatenation **must** have a space before and after each concatenating operator.

```php
$new_string = 'Johnny ran ' . $distance . ' miles on ' . $day . ' morning.';
```

### Control Structures
`if`/`else`/`for`/`while`/`try` always have braces and always go on multiple lines.
```php
	if (condition) {
    	// expressions
	}
 
	while (condition) {
    	// expressions
	}
 
	for (var i = 0; i < 100; i++) {
    	// expressions
	}
 
	if (condition) {
    	// expressions
	} else if (condition) {
    	// expressions
	} else {
    	// expressions
	}
 
	try {
    	// expressions
	} catch (e) {
    	// expressions
	}
```
### Functions/Methods

Function/method brackets go on a new line aligned with the `function` declaration.
```php
function someFunction()
{
    // function body
}
```