HTeaLeaf includes a built-in  transcompiler that allows you to **generate and embed JavaScript directly from Python**.  
This makes it possible to interact with the browser DOM or call client-side APIs without leaving Python syntax.

## `JSCode`: Writing JavaScript inline

`JSCode` represents a reference to a JavaScript expression or object.  
It can be used anywhere inside HTeaLeaf elements, event handlers, or custom scripts.

```python
from HTeaLeaf.Magic.Common import JSCode

document = JSCode("document")

button("Show Value").attr(onclick=document.getElementById("input1").value)
```
The line above will be translated into valid JavaScript when rendered to the client.

## script(): Declaring global JavaScript
The script() helper lets you embed JavaScript code directly into the rendered page.
Any global functions or variables you declare there become accessible to all elements and events.

Example:
```python 
from HTeaLeaf.Html.Elements import script

script("""
function addTodoIfNotEmpty(inputId, store) {
    let val = document.getElementById(inputId).value;
    if (val.trim() !== "") {
        store.set("todo", {"done": false, "value": val});
        document.getElementById(inputId).value = "";
    } else {
        alert("empty task");
    }
}
""")
```
HTeaLeaf automatically injects these scripts into the page when rendering.



## Example: Using JSCode in event handlers
```Python 
window = JSCode("window")

button("Logout").attr(onclick=window.location.replace("/logout"))
```
Resulting JavaScript:
```html
<button onclick="window.location.replace('/logout')">Logout</button>
```
This allows you to declaratively bind browser logic while keeping all the code written in Python.


## JSFunctions and PY2JS

JSFunctions are objects that represents a function in JavaScript. 
To declare a JSFunction you could use the `@JS` decorator into a python function and it will be transcribed to JS

```Python 
from HTeaLeaf.JS import js 

def Home():
    
    @js
    def show_alert(message):
        if message != "":
            alert(message)
        else: 
            console.log("No message provided")
```

this will be transcribed to 

```js
function show_alert(message) {
  if (message != "") {
    alert(message)
  } else {
    console.log("No message provided")
  }
}
````

and injected in the page as script 


## Low-level JS helpers
HTeaLeaf includes a few convenience helpers that return JSCode objects for common patterns.

### Dom(query)
Shorthand for document.querySelector():
```Python
from HTeaLeaf.JS.Common import Dom

Dom("#myInput")  # -> JSCode("document.querySelector(`#myInput`)")
```
### Not(code)
Negates a JavaScript condition:
```Python
from HTeaLeaf.JS.Common import Not

Not(JSCode("isVisible"))  # -> JSCode("!isVisible")
```
### Set(target, value)
Assigns a JS expression:

```Python
from HTeaLeaf.JS.Common import Set

Set(JSCode("count"), 10)  # -> JSCode("count = 10")
```
