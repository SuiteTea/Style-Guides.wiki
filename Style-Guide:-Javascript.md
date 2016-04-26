**NOTE: Still under development.**

# JavaScript All The Things...

This guideline provided acts as a standard for developing web sites and applications with JavaScript.

* [Resources/References](https://github.com/SuiteTea/Style-Guides/wiki/Style-Guide:-Javascript#resourcesreferences)
* [Formatting](https://github.com/SuiteTea/Style-Guides/wiki/Style-Guide:-Javascript#formatting)
* [Naming Conventions](https://github.com/SuiteTea/Style-Guides/wiki/Style-Guide:-Javascript#naming-conventions)
* [Comments/DocBlocks](https://github.com/SuiteTea/Style-Guides/wiki/Style-Guide:-Javascript#commentsdocblocks)
* [Control Structures](https://github.com/SuiteTea/Style-Guides/wiki/Style-Guide:-Javascript#control-structures)

## Resources/References

Below is a list of resources and references that were used in order to put together these guidelines.

* [Mozilla Developer Network JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
* [JSDoc](http://usejsdoc.org)
* [Vue.js](http://vuejs.org)

## Formatting

### Indentation

Code must use 4 spaces for indentation, not tabs. You can usually setup tabbed indentation to use 4 spaces instead of tabs. Here is some help for [PHPStorm](https://www.jetbrains.com/help/phpstorm/2016.1/changing-indentation.html#1).

### Files

* Lines **must** use the Unix LF (linefeed) line ending.
* All .js files **must** end with a single blank line.

### Lines

* Lines **should** stick to a maximum length of 80 characters; lines exceeding this maximum should be split into multiple subsequent lines of the same maximum length.
* No trailing whitespace at the end of non-blank lines.
* Blank lines may be added to improve readability and to indicate related blocks of code.

### File Names

JavaScript filenames should match their object names and contain the type of object it is. For instance, if you have a `TacoService` object you would name it such as `TacoService.js`. 

Same would go for controllers, components, directives and filters etc. So, a `TacoController` object would have a file name of `TacoController.js`.

## Naming Conventions

### Constants

Constants should be capitalized and defined as a constant.

```js
const TACOS = 20;
```

### Variables

Variables should be defined using camelCase and descriptive.

```js
// integer
var howManyTacos = 50;

// boolean
var doYouLikeTacos = true;

// string
var whereToGetTacos = 'Taco Bell';

// array
var tacoJoints = [
    'Taco Bell', 
    'Taco in a Bag',
    'Tacopocalypse',
    'Automatic Taco'
];

// object
var tacoSauceLevels = {
    one: 'Mild',
    two: 'Medium',
    three: 'Hot',
    four: 'Dang',
    five: 'WTF!',
};
```

### Strings

* Single-quotes (') are preferred to double-quotes (").
* String concatenation **must** have a space before and after each concatenating operator.

```js
var person = 'Bob Barker';
var message = person + ' loves tacos.';
```

### Functions/Methods

Functions and methods should be defined using camelCase and descriptive and if at all possible named accordingly to the action that is taking place.

```js
function helloTaco () 
{
    console.log('Hello Taco');
}

function getTaco (id)
{
    return $.get('tacos/' + id, function(data) {
        console.log(data);
    });
}

function getTacos ()
{
    return $.get('tacos', function(data) {
        console.log(data);
    });
}
```

### Objects

Objects should be defined using UpperCamelCase (PascalCase) and descriptive. This is the same if using classes with [Babel](https://babeljs.io/docs/learn-es2015/#classes).

```js
import $ from '../libs/jquery';
import jQuery from '../libs/jquery';

TacoService
{
    getTaco (id)
    {
        return $.get('tacos/' + id, function(data) {
            console.log(data);
        });
    },

    getTacos ()
    {
        return $.get('tacos', function(data) {
            console.log(data);
        });
    }
}
```

## Comments/DocBlocks

_"Always code as if the guy who ends up maintaining your code will be a violent psychopath who knows where you live." - John Woods_

All code **must** be documented using comments for standard JavaScript code and DocBlocks for object methods.

**This is a single line comment.**

```js
// Let's taco bout it.
```

**This is a multi-line comment block.**

```js
/**
 * Tacos!
 * More Tacos!
 * Even More Tacos!
 */
```

**Here we have a controller object containing methods commented with DocBlocks.**

```js
import TacoService from '../services/TacoService';

TacoController
{
    /**
     * Constructor.
     * 
     * @constructor
     * @return void
     */
    init ()
    {
        var tacos = 1000;
    },
    
    /**
     * Get a single taco.
     * 
     * @param {int} id
     * @return int
     */
    getTaco (id)
    {
        return TacoService.getTaco(id);
    },
    
    /**
     * Get all the tacos.
     * 
     * @return int
     */
    getTacos ()
    {
        return TacoService.getTacos();
    }
}
```

## Control Structures

`if`/`else if`/`else`/`ternary`/`for`/`while` always have braces and always go on multiple lines.

**Define a set of tacos.**

```js
var tacos = 1000;
```

**Run an if check on the total of tacos.**

```js
if (tacos > 0) {
    console.log('Eat those tacos.');
}
```

**Run an if/else if/else check on the total of tacos.**

```js
if (tacos == 0) {
    console.log('No more tacos. Sad Panda!');
} else if (tacos == 10) {
    console.log('Eat those 10 tacos.');
} else {
    console.log('That\'s a lot of tacos to eat.');
}
```

**Define a variable using a ternary condition.**

```js
var eat = tacos > 10 ? 'Yippie!' : 'Lame!';
```

**Loop though all tacos.**

```js
for (var i = 0; i < tacos; i++) {
    console.log('Eating taco :' + i);
}
```

**Run a conditional while loop through all tacos.**

```js
while (tacos > 0) {
    console.log('Eat those tacos.');
}
```

