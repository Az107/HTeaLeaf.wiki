
## Server initialisation
The entry point of any TeaLeaf app is the object server in any of its variants , currently `wsgi` is the recommended.

TeaLeaf is compatible with CGI and WSGI

```python
from TeaLeaf.Server.WSGI import WSGI

app = WSGI()

application = app.wsgi_app  # WSGI entrypoint

if __name__ == "__main__":
    from wsgiref.simple_server import make_server

    with make_server("", 8000, application) as server:
        print("Serving on http://127.0.0.1:8000")
        try:
            server.serve_forever()
        except KeyboardInterrupt:
           print("\rBye")
```
This could be used with any WSGI server (like uvicorn) but for development proposes we will use the basic server that comes with python `wsgiref.simple_server`

The object server manages:
- Rute registry `@app.route`
- Manage sessions
- Expose the specific server functionality

## Path declaration

In TeaLead the routes are declared with the decorator `@app.route(path)`

```Python 
@app.route("/hello")
def hello():
    return "Hello World!"
```
Each function route should return a valid http response: 
- String
- Dict (JSON)
- Byte array
- HTML object made with `TeaLead.Html.Elements`
- Full HTTP tuple (status, headers, body)

## Path parameters
Its posible to define dynamic paths with curly brackets {}:

```Python 
@app.route("/hello/{name}")
def greet(name):
    return f"Hello {name}!"
```
This will inject the arguments from the path to the function.
and when /hello/John is called it will return "Hello John"

## req access
The function route could also receive a argument req: HttpRequest

```Python 
@app.route("/echo")
def echo(req: HttpRequest):
    return {
        "method": req.method,
        "path": req.path,
        "body": req.text(),
        "json": req.json(),
    }
```

## Routes with session
For functions that needs to access the user session , simply add `session: Session` to the arguments of the function 

```Python 
from TeaLeaf.Server.Server import Session

@app.route("/profile")
def profile(session: Session):
    if session.has("userName"):
        return f"Welcome {session['userName']}"
    return "Please log in"
```