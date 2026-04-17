# 🍃 Welcome to HTeaLeaf
 
> *"Hoja de HyperTe"* — A Python server-side rendering framework with selective Python-to-JavaScript compilation.
 
HTeaLeaf is an opinionated Python web framework that collapses architectural decision space. Instead of a collection of utilities, it gives you a **coherent mental model**: state management, rendering strategy, and backend integration working together from the start.
 
Part of the tea-themed open-source ecosystem by [Az107](https://github.com/Az107), alongside **HTeaPot** (Rust HTTP server) and **Cafetera**. The "H" prefix references HTTP and the classic 418 *I'm a Teapot* status code.
 
---
 
## Why HTeaLeaf?
 
Most web frameworks hand you a toolkit and leave the architecture to you. HTeaLeaf takes the opposite approach: **opinionated constraints are a feature, not a limitation**.
 
- **One rendering model.** Server-side rendering with surgical, opt-in client interactivity — no hydration mismatch, no bundle bloat by default.
- **One state model.** `Store` for module-level shared state, `LocalState` / `use_state()` for route-scoped state. The rules are strict and intentional.
- **Explicit Python/JS boundary.** The `.js` namespace on state objects makes the compilation boundary visible in your code. `store.update(...)` runs at render time (Python). `store.js.update(...)` compiles to JavaScript and runs in the browser.
- **LLM-friendly by design.** Low implicit behavior means code-generation tools perform better. Constrained frameworks thrive in an LLM-assisted world.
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
│  ├─ WSGI # WSGI adapter
│  ├─ ASGI # ASGI adapter
│  └─ CGI # CGI adapter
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
from HTeaLeaf.server import ASGI
from HTeaLeaf.state import use_state
from HTeaLeaf.js import js
from HTeaLeaf.elements import div, button, p
 
count = use_state(0)
 
@js
def increment():
    count.js.update(count + 1)
 
@route("/")
def index():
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
- **[[The @js Decorator]]** — Writing client-side logic in Python
- **[[The .js Namespace]]** — Understanding the Python/JS boundary
- **[[RenderContext]]** — How request isolation works
- **[[Auto-injection]]** — How JS and state reach the `<head>`
- **[[HTeaPot Integration]]** — Running with the HTeaPot HTTP server
- **[[Contributing]]** — How to contribute to HTeaLeaf
---
 
## Related Projects
 
| Project | Language | Role |
|---|---|---|
| [HTeaPot](https://github.com/Az107/hteapot) | Rust | HTTP server  |
| HTeaLeaf | Python | SSR framework (this project) |
| [Cafetera](https://github.com/Az107/cafetera) | Rust | API mocker  |
 
---
