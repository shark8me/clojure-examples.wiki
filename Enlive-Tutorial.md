This is a tutorial for Enlive, an HTML templating library from Clojure.
Using Enlive, we can have a pure HTML template created by a UI designer, and
have a Clojure developer add the dynamic content without having to mix code and html
in other template systems (e.g. JSP, Velocity etc).

Since Enlive works by modifying HTML content, we use the Hiccup library
to generate some HTML templates.
We'll create some html snippets to start with

```clojure
(hc/html [:div]))
```
```html
<div></div>
```
```clojure
(hc/html [:div [:h1]))
```
"<div><h1></h1></div>"

Lets add some text to the h1 tag
```clojure
(hc/html [:div [:h1 "head"]))
```
"<div><h1>head</h1></div>"
