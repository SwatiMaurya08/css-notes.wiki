## Syntax

A CSS comprises of style rules that are interpreted by the browser and then applied to the corresponding elements in your document. A style rule is made of three parts −

1. **Selector** − A selector is an HTML tag at which a style will be applied. This could be any tag like `<h1>` or `<table>` etc.

2. **Property** − A property is a type of attribute of HTML tag. Put simply, all the HTML attributes are converted into CSS properties. They could be color, border etc.

3. **Value** − Values are assigned to properties. For example, color property can have value either red or #F1F1F1 etc.

You can put CSS Style Rule Syntax as follows −
```html
selector { property: value }
```


Example
```html
p {
  color: red;
  text-align: center;
}
```
* p is a selector in CSS (it points to the HTML element you want to style: `<p>`).
* color is a property, and red is the property value.
* text-align is a property, and center is the property value.


You can define selectors in various simple ways based on your comfort. Let me put these selectors one by one.

1. The Type Selectors

This is the same selector we have seen above. Again, one more example to give a color to all level 1 headings −
```html
h1 {
   color: #36CFFF; 
}
```

2. The Universal Selectors

Rather than selecting elements of a specific type, the universal selector quite simply matches the name of any element type −
```html
* { 
   color: #000000; 
}
```
This rule renders the content of every element in our document in black.

3. The Descendant Selectors

Suppose you want to apply a style rule to a particular element only when it lies inside a particular element. As given in the following example, style rule will apply to `<em>` element only when it lies inside `<ul>` tag.
```html
ul em {
   color: #000000; 
}
```

4. The Class Selectors

You can define style rules based on the class attribute of the elements. All the elements having that class will be formatted according to the defined rule.
```html
.black {
   color: #000000; 
}
```
This rule renders the content in black for every element with class attribute set to black in our document. You can make it a bit more particular. For example −
```html
h1.black {
   color: #000000; 
}
```
This rule renders the content in black for only `<h1>` elements with class attribute set to black.

5. The ID Selectors

You can define style rules based on the id attribute of the elements. All the elements having that id will be formatted according to the defined rule.
```html
#black {
   color: #000000; 
}
```
This rule renders the content in black for every element with id attribute set to black in our document. You can make it a bit more particular. For example −
```html
h1#black {
   color: #000000; 
}
```
This rule renders the content in black for only `<h1>` elements with id attribute set to black.

The true power of id selectors is when they are used as the foundation for descendant selectors, For example −
```html
#black h2 {
   color: #000000; 
}
```
In this example all level 2 headings will be displayed in black color when those headings will lie with in tags having id attribute set to black.