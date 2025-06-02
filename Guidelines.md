## General Code Quality Guidelines
Welcome to the Code Quality page, find out how we like to work at Whondo.
### Naming Conventions
These are in line with both PEP standards and JS best practices. Use camel case for JS and snake case for Python, for constants in both use UPPER CASE to differentiate constant variables. 
JavaScript
```javascript
let variableName = "Whondo";
const VARIABLE = "Whondo";
```

```python
variable_name:str = "Whondo"
VARIABLE_NAME:str = "Whondo"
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

COMMENT COMMENT COMMENT! At least while you're working, remember we can always remove and refactor before merging :+1: 
```javascript
function sumTwoNumbers() {
    a = parseInt(document.getElementById("a").value);
    b = parseInt(document.getElementById("b").value);
    result = document.getElementById("result");
    
    if ()
}
```