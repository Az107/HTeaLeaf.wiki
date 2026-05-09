# 🍃 Welcome to HTeaLeaf
 
> *"Hoja de HyperTe"* — A Python server-side rendering framework with selective Python-to-JavaScript compilation.
 
HTeaLeaf is an opinionated Python web framework. It has clear opinions about where state lives (the server), how the DOM updates (server-authoritative reconciliation), and where the Python/JS boundary sits (explicit, in your code). 
 
---
 
## Why HTeaLeaf?
 
### One language, one codebase.
HTeaLeaf lets you build full web applications in pure Python: components, state, interactivity and all. No context switching, no separate frontend build step, no state synchronization between client and server.
When you need JavaScript, it's there: via transpiled Python, raw JS blocks, external files, or CDNs. 
 
- **One rendering model.** Server-side rendering with surgical, opt-in client interactivity — no hydration mismatch, no bundle bloat by default.
- **Reusable components.** Components are plain Python functions. Share them across routes, compose them, pass arguments. it's just Python.
- **One state model.** `Store` for module-level shared state, `LocalState` / `use_state()` for frontend state.
- **Explicit Python/JS boundary.** The `.js` namespace on state objects makes the compilation boundary visible in your code. `store.update(...)` runs at render time (Python). `store.js.update(...)` compiles to JavaScript and runs in the browser.


Components as plain Python functions make HTeaLeaf code easy to read, write, and generate.

---
 
## Core Concepts
 
### Rendering
 
HTeaLeaf renders routes server-side and injects only the JavaScript that your `@js`-decorated functions require. There is no default client-side framework — the browser receives HTML with targeted interactivity attached.
 
### State
 
| Primitive | Scope | Lives in |
|---|---|---|
| `Store()` | Module-level, shared across requests | Module global |
| `use_state()` / `LocalState` | Route-scoped, per-render | Handler function |
 

### The `@js` Decorator
 
The `@js` decorator marks a Python function for transpilation to JavaScript. HTeaLeaf's AST transformer rewrites Python variable names to their stable JS identifiers before compilation, so you write Python and get correct JS.
 
```python
from HTeaLeaf import js, use_state
 
counter = use_state(0)
 
@js
def increment():
    counter.set(counter + 1)
```
 
### The `.js` Namespace
 
State objects expose a `.js` property returning a `JSCode`. This makes the execution boundary explicit:
 
```python
# Runs server-side at render time:
store.update(new_value)
 
# Compiles to JavaScript, runs in the browser:
store.js.update(new_value)
store.js.delete()
```
 
### Auto-injection
 
`RenderContext` (backed by `threading.local()`) automatically registers `@js` functions and `use_state()` initializers during route execution. You don't manage `<script>` tags manually — the framework's `Injector` traverses the render tree and places everything in `<head>` for you.
 
---
 
## Project Structure
 
```
HTeaLeaf/
├─ Elements/
│  ├─ Elements # HTML elements like h1, button ...
│  └─ Component # Core HTML component class
├─ Server/
│  ├─ Server # Server core logic
│  └─ Adapter
│     ├─ WSGI # WSGI adapter
│     ├─ ASGI # ASGI adapter
│     └─ CGI # CGI adapter
├─ JS/
│  ├─ js # @JS decorator
│  ├─ JSCode 
│  └─ Common/ # Common JSCode 
└─ State/
```
 
---
 
## Installation
 
```bash
pip install HTeaLeaf
```
 
---
 
## Quick Example
 
```python
from HTeaLeaf import htealeaf, adapters use_state
from HTeaLeaf.js import js
from HTeaLeaf.elements import div, button, p

app = htealeaf()
 
@app.route("/")
def index():
    count = use_state(0)
    
    @js
    def increment():
        count.js.update(count + 1)
        
    return 
        div(
            p(f"Count: {count}"),
            button("Click me", onclick=increment)
        )
```
 
---
 
## Wiki Pages
 
- **[[Installation]]** — Requirements and setup
- **[[Routing]]** — Defining routes and handlers
- **[[State Management]]** — `Store`, `use_state`, and `LocalState`
    - [[Store]]: Server side state
    - [[Session]]
    - [[LocalState]]: Client side state
- **[[JSCode and JS from Python]]** — Writing client-side logic in Python
- **[[RenderContext]]** — How request isolation works
- **[[Auto-injection]]** — How JS and state reach the `<head>`
- **[[Contributing]]** — How to contribute to HTeaLeaf
---
 
## Related Projects
 
| Project | Language | Role |
|---|---|---|
| [HTeaPot](https://github.com/Az107/hteapot) | Rust | HTTP server  |
| HTeaLeaf | Python | SSR framework (this project) |
| [Cafetera](https://github.com/Az107/cafetera) | Rust | API mocker  |
 
---
