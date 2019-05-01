# What's web?

World wide wed (or Web) is an information space where content resources can be found uniquely. A simple web page is a resource. 

A specific class of programs was written in order to support information on web. Those programs are called "Web Browsers", or Browsers. 

A Browser is a program which basically interprets and executes pages containing:

* HTML, a markup language used to organise content statically inside the page
* CSS, a style sheet language that defines "styling" to the HTML content
* Javascript, a programming language which can be used optionally to apply some "logic" and "dynamism" to the HTML content

# Tutorial Web

### Requirements

* a Web Browser (Chrome, Firefox, Safari, Edge)

### A simple HTML content without CSS and Javascript

1. Create a file named `tutorial.html`:
```
<html>
    <body>
        <h1>Hello World</h1>
    </body>
</html>
```

2. Run `open tutorial.html` to open in the browser

### A simple HTML with CSS

1. Create a file named `tutorial-css.html`:
```
<html>
    <style>
        h1 {
            color: red;
        }
    </style>

    <body>
        <h1>Hello World</h1>
    </body>
</html>
```

2. Run `open tutorial-css.html` to open in the browser

### A simple HTML with CSS and JS

1. Create a file named `tutorial-css-js.html`:
```
<html>
    <style>
        h1 {
            color: red;
        }
    </style>

    <body>
        <h1>Hello World</h1>
    </body>

    <script>                      
        alert("Hi from Javascript!")
    </script>                     
</html>
```

2. Run `open tutorial-css-js.html` to open in the browser

For more examples in this tutorial, please check out [this page](https://github.com/leandronsp/endinir/tree/master/programming/web)