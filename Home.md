# Welcome to the TeaLeaf!
> [!WARNING]  
> TeaLeaf is still in early development, at the moment not exist a public package and its not recommended for production yet

## What is **TeaLeaf** ? 
TeaLeaf is a declarative web framework. Inspired in the reactivity of the model frameworks for frontend but in python and running in the backend with SSR(Server Side Rendering)


Quick example:
```Python
from TeaLeaf.Server.WSGI import WSGI
app = WSGI()

@app.route("/")
def home():
    return html(h1("Welcome to TeaLeaf"))

```

As you can see TeaLeaf allows define paths, and build HTML components in a expressive way using pure Python.

## What can do?

This is a list of all the actual and planned capabilities of TeaLeaf

- [x] Declarative HTML components
- [x] Path mapping
- [x] Server Side State (Stores)
- [x] JS transcription from python
- [ ] Client Side state
- [ ] State hooks
- [ ] Template system
- [ ] Persistent Store (redis,SQL...)
- [ ] CLI 
- [ ] Render optimisation


© 2025 — TeaLeaf Framework
Made with 🍃 and Python.