## Inclusion

There are four ways to associate styles with your HTML document. Most commonly used methods are inline CSS and External CSS.

### Embedded CSS - The `<style>` Element

You can put your CSS rules into an HTML document using the `<style>` element. This tag is placed inside the `<head>`...`</head>` tags. Rules defined using this syntax will be applied to all the elements available in the document.

Example
```html
<!DOCTYPE html>
<html>
   <head>
      <style type = "text/css" media = "all">
         body {
            background-color: linen;
         }
         h1 {
            color: maroon;
            margin-left: 40px;
         }
      </style>
   </head>   
   <body>
      <h1>This is a heading</h1>
      <p>This is a paragraph.</p>
   </body>
</html>
```

### Inline CSS - The style Attribute

You can use style attribute of any HTML element to define style rules. These rules will be applied to that element only. Here is the generic syntax −
```html
<element style = "...style rules....">
```
Example
```html
<html>
   <head>
   </head>

   <body>
      <h1 style = "color:#36C;"> 
         This is inline CSS 
      </h1>
   </body>
</html>
```

### External CSS - The `<link>` Element

The `<link>` element can be used to include an external stylesheet file in your HTML document.

An external style sheet is a separate text file with .css extension. You define all the Style rules within this text file and then you can include this file in any HTML document using `<link>` element.

Here is the generic syntax of including external CSS file −
```html
<head>
   <link type = "text/css" href = "..." media = "..." />
</head>
```

Example

Consider a simple style sheet file with a name mystyle.css having the following rules −
```html
h1, h2, h3 {
   color: #36C;
   font-weight: normal;
   letter-spacing: .4em;
   margin-bottom: 1em;
   text-transform: lowercase;
}
```
Now you can include this file mystyle.css in any HTML document as follows −
```html
<head>
   <link type = "text/css" href = "mystyle.css" media = " all" />
</head>
```

### Imported CSS - @import Rule

`@import` is used to import an external stylesheet in a manner similar to the `<link>` element. Here is the generic syntax of @import rule.
```html
<head>
   @import "URL";
</head>
```
Here URL is the URL of the style sheet file having style rules. You can use another syntax as well −
```html
<head>
   @import url("URL");
</head>
```

Example

Following is the example showing you how to import a style sheet file into HTML document −
```html
<head>
   @import "mystyle.css";
</head>
```

## CSS Comments

Many times, you may need to put additional comments in your style sheet blocks. So, it is very easy to comment any part in style sheet. You can simple put your comments inside /*.....this is a comment in style sheet.....*/.

You can use /* ....*/ to comment multi-line blocks in similar way you do in C and C++ programming languages.

