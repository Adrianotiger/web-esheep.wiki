Once you have the [JavaScript script in the header](https://github.com/Adrianotiger/web-esheep/wiki/Add-eSheep-script), you can add one or more sheeps writing only 2 lines of code:

```Javascript
var esheep = new eSheep();
esheep.Start();
```

If you don't know how to write it inside your HTML page, put it at the end of your body:
```Html
<html>
  <head>
    ...
    <script src="https://adrianotiger.github.io/web-esheep/src/esheep.js"></script>
    ...
  </head>
  <body>
    ...
    <script>
      var esheep = new eSheep();
      esheep.Start();
    </script>
  </body
</html>
```

The first line: `var esheep = new eSheep();` creates a new object from the eSheep class.

The second line: `ehseep.Start();` will load the default XML animation and start it once loaded.

The XML contains all images, all animations and all commands for the movements. You can create your own XML (animation) if you want.