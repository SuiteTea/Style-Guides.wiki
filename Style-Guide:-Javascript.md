**NOTE: Still under development.**

# JavaScript All The Things...

This [JavaScript Guideline](https://github.com/SuiteTea/Style-Guides/wiki/Style-Guide:-Javascript) provided acts as a standard for developing web sites and applications. code snippets and resources were taken from the [Mozilla Developer Network JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript) section mainly since it is the most complete and updated regularly.

## Naming Conventions

**Constants** should be capitalized and defined as a constant

```js
const TACOS = 20;
```

**Variables** should be defined using camelCase and descriptive.

```js
var howManyTacos = 50; // integer
var doYouLikeTacos = true; // boolean
var whereToGetTacos = 'Taco Bell'; // string
```

**Methods** should be defined using camelCase and descriptive and if at all possible named accordingly to the action that is taking place.

```js
function helloTaco () 
{
    console.log('Hello Taco');
}

function getTacos ()
{
    return $.get('tacos', function(data) {
        console.log('How many tacos have been eaten ' + data.tacos.length);
    });
}

function postTacos (id)
{
    return $.post('tacos', function(data) {
        console.log(data);
    });
}
```

**Objects** should be defined using UpperCamelCase (PascalCase) and descriptive. This is the same if using classes with [Babel](https://babeljs.io/docs/learn-es2015/#classes)

```js
TacoService
{
    getTacos ()
    {
        return $.get('tacos', function(data) {
            console.log('How many tacos have been eaten ' + data.tacos.length);
        });
    },

    postTacos (id)
    {
        return $.post('tacos', function(data) {
            console.log(data);
        });
    }
}
```