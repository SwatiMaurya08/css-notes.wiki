## Images

Images play an important role in any webpage. Though it is not recommended to include a lot of images, but it is still important to use good images wherever required.

CSS plays a good role to control image display. You can set the following image properties using CSS.

* The **border property** is used to set the width of an image border.
* The **height property** is used to set the height of an image.
* The **width property** is used to set the width of an image.
* The **-moz-opacity property** is used to set the opacity of an image.

Example
```html
<html>
   <head>
   </head>

   <body>
      <img style = "border:0px;" src = "/css/images/logo.png" />
      <br />
      <img style = "border:3px dashed red;" src = "/css/images/logo.png" />
   </body>
</html> 
```

## Links

You can set following properties of a hyper link −

We will revisit the same properties when we will discuss Pseudo-Classes of CSS.

* The **:link signifies** unvisited hyperlinks.
* The **:visited signifies** visited hyperlinks.
* The **:hover signifies** an element that currently has the user's mouse pointer hovering over it.
* The **:active signifies** an element on which the user is currently clicking.

Usually, all these properties are kept in the header part of the HTML document.

**Remember**   -  a:hover MUST come after a:link and a:visited in the CSS definition in order to be effective. Also, a:active MUST come after a:hover in the CSS definition as follows −

Example
```html
<style type = "text/css">
   a:link {color: #000000}
   a:visited {color: #006600}
   a:hover {color: #FFCC00}
   a:active {color: #FF00CC}
</style>
```

Example
```html
<html>
   <head>
      <style type = "text/css">
         a:active {color: #FF00CC}
      </style>
   </head>

   <body>
      <a href = "">Link</a>
   </body>
</html> 
```