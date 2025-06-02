## General Code Quality Guidelines
Welcome to the Code Quality page, find out how we like to work at Whondo.
### Naming Conventions
These are in line with both PEP standards and JS best practices. Use camel case for JS and snake case for Python, for constants in both use UPPER CASE to differentiate constant variables. 
JavaScript
```javascript
let variableName = "Whondo";
const VARIABLE = "Whondo";
```
For Python variables, whenever possible enforce type for safety using the `variable:type` syntax. 
```python
variable_string:str = "Whondo"
variable_int:int = 1234
CONSTANT_VARIABLE_STRING:str = "Whondo"
CONSTANT_VARIABLE_INT:int = 1234
```
For naming variables, be descriptive but shorten if possible, so if we want a variable to define a user who is verified, we could define as:
```javascript
let userVerified = new User();
// not
let vu = new usr();
```
```python
verified_user = User()
# not
vu = usr()
```
### Commenting
When commenting on code we like to stick with a less is more approach, for example one multi-line comment above or inside a function should explain all functionality. 

For more complex code feel free to add in-line comments but try and keep the variable names descriptive so that comments are not necessary.

```javascript
/** 
 * @brief This function takes two integers, validates type and returns the sum or an error.
 * @param {int} a
 * @param {int} b
 * @returns Sum of a and b
 */
function sumTwoNumbers() {

    a = parseInt(document.getElementById("a").value);
    b = parseInt(document.getElementById("b").value);
    result = document.getElementById("result");
    
    if (Number.isInteger(a) && Number.isInteger(b)) {
        result.innerHTML = "Sum of " + a + " + " + b + " = " + (a + b);
    } else {
        result.innerHTML = "ERROR: Invalid datatype for a or b";
    }
}
```
```python
def sum_two_numbers(a:int, b:int) -> int:
    """
    This function takes two integers and returns the sum of a and b.
    
    Args:
        a (int): comparable value a
        b (int): comparable value b

    Returns:
        int: sum of a and b
    """
    return a + b


```
Yes the JavaScript looks horrendous, to be honest that is a lot of work for type validation but there you are! Essentially we aim to provide a nice overview with explanation about the parameters to help with maintainability and consistency.

Always ensure that the code comments are written with good grammar and for the love of god DO NOT USE AMERICAN SPELLINGS! If you are building an object use 'create' rather than 'initialise' I personally prefer it and it is more English and sounds cooler, for example:
```javascript
function createObject(value1, value2) {
    const object = new Object(value1, value2);
    return object;
}

const object = createObject(value1, value2);

```
#### Useful tools
If you are using VSCode, use doxygen generator for javascript and autoDocustring for Python to generate templates for documentation.
###  