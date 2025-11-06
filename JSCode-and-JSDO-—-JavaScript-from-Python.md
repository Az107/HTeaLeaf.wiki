TeaLeaf includes a built-in mini transcompiler that allows you to **generate and embed JavaScript directly from Python**.  
This makes it possible to interact with the browser DOM or call client-side APIs without leaving Python syntax.

## 🧩 `JSCode`: Writing JavaScript inline

`JSCode` represents a reference to a JavaScript expression or object.  
It can be used anywhere inside TeaLeaf elements, event handlers, or custom scripts.

```python
from TeaLeaf.Magic.Common import JSCode

document = JSCode("document")

button("Show Value").attr(onclick=document.getElementById("input1").value)
```
The line above will be translated into valid JavaScript when rendered to the client.

## script(): Declaring global JavaScript
The script() helper lets you embed JavaScript code directly into the rendered page.
Any global functions or variables you declare there become accessible to all elements and events.

Example:
```python 
from TeaLeaf.Html.Elements import script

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
TeaLeaf automatically injects these scripts into the page when rendering.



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


## JSDO: JavaScript Store Bridge
JSDO is a helper class that acts as a bridge between TeaLeaf stores/states and the browser’s runtime.

It creates a client-side JavaScript object that mirrors a Python Store or use_state() instance.

```python
from TeaLeaf.Magic.Common import JSDO

store = JSDO("Store", {"counter": 0})
```
When you call store.new(), TeaLeaf generates and injects JavaScript code like:
```js
const store_ab123 = new Store({"counter": 0})
```
The generated variable name (store_ab123) is unique to avoid conflicts.

## JSDO methods
| Method              | Description                                              | JS Generated               |
|---------------------|----------------------------------------------------------|----------------------------|
| .new()              | Returns a `<script>` element that initializes the JS store | store.new()                |
| .get(key)           | Returns a JSCode to access a value                       | store.get("counter")       |
| .set(key, value)    | Creates JS to set a new value                            | store.set("counter", 5)    |
| .update(key, delta) | Updates values reactively                                | store.update("counter", 1) |
| .delete(key)        | Removes an entry                                         | store.delete("counter")    |

Each call returns a JSCode object that can be used in TeaLeaf’s declarative event bindings.

## How JSDO builds JavaScript
Internally, JSDO serializes arguments into valid JavaScript by:
- JSON-encoding Python objects.
- Automatically unwrapping JSCode objects to insert their raw JS content.

That code is then injected and executed in the browser when triggered

## Low-level JS helpers
TeaLeaf includes a few convenience helpers that return JSCode objects for common patterns.

### Dom(query)
Shorthand for document.querySelector():
```Python
from TeaLeaf.Magic.Common import Dom

Dom("#myInput")  # -> JSCode("document.querySelector(`#myInput`)")
```
### Not(code)
Negates a JavaScript condition:
```Python
from TeaLeaf.Magic.Common import Not

Not(JSCode("isVisible"))  # -> JSCode("!isVisible")
```
### Set(target, value)
Assigns a JS expression:

```Python
from TeaLeaf.Magic.Common import Set

Set(JSCode("count"), 10)  # -> JSCode("count = 10")
```

