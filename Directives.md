Here are list of directives that **ngAgile** has.

```javascript
lazy-load // apply lazy load when document is scrolled 70% from window.
```

###1. Lazy Load

***

Usage:

```html
<div lazy-load callback="getData()"></div>
```

Where `getData` is come controller function that fetches content via ajax.