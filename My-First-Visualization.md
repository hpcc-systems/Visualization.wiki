# My First Visualization
This walk-though will:
* Embed a simple Column Chart in a web page.
* Load it with some simple data.
* Change some properties.
* Handle a click event.

1 - Use the CDN server to include the AMD version of the framework:
_see [Including the Framework](https://github.com/hpcc-systems/Visualization/wiki/Including-the-Framework) for more information_
```html
<head>
...
    <script src="http://viz.hpccsystems.com/v1.6.6/dist-amd/hpcc-viz.js"></script>
    <script src="http://viz.hpccsystems.com/v1.6.6/dist-amd/hpcc-bundles.js"></script>
    <script>
        require.config({
            paths: {
                "src": "http://viz.hpccsystems.com/v1.6.6/dist-amd",
                "font-awesome": "http://viz.hpccsystems.com/v1.6.6/dist-amd/font-awesome/css/font-awesome.min"
            }
        });
    </script>
...
</head>
```
2 - Add a target ```div``` to the ```body``` of your web page.

**Note**:  The widget will automatically resize to fit this ```div```, so you will need to ensure it is not 0px height:
```html
<body>
...
    <div id="myViz" style="width:640px; height:480px">
    </div>
...
</body>
```
3 - Add a ```script``` section which fetches the required widget class from the server using require.
```html
<script>
    require(["src/chart/Column"], function (Column) {
        //...more to follow...
    });
</script>
```
4 - Creates a new instance of the viz.
```html
<script>
    require(["src/chart/Column"], function (Column) {
        var myCol = new Column()
            //...more to follow...
        ;
    });
</script>
```

5 - Set the target ```div``` for the the visualization.
```html
<script>
    require(["src/chart/Column"], function (Column) {
        var myCol = new Column()
            .target("myViz")
            //...more to follow...
        ;
    });
</script>
```
6 - Load some Data.  

**Note**:  Data is loaded in two steps ```columns``` and ```data```.  The structure of the data has been designed to resemble a spreadsheet, where the columns call would be row 0 and the data would be the rest.

**Note II**:  The reason for two separate calls, is that often you want to initialize a chart before the actual data arrives.
```html
<script>
    require(["src/chart/Column"], function (Column) {
        var myCol = new Column()
            .target("myViz")
            .columns(["Subject", "Year 1", "Year 2"])
            .data([
                ["Math", 66, 72],
                ["History", 88, 82],
                ["Science", 77, 78]
            ])
            //...more to follow...
        ;
    });
</script>
```
7 - Finally the visualization is rendered.
```html
<script>
    require(["src/chart/Column"], function (Column) {
        var myCol = new Column()
            .target("myViz")
            .columns(["Subject", "Year 1", "Year 2"])
            .data([
                ["Math", 66, 72],
                ["History", 88, 82],
                ["Science", 77, 78]
            ])
            .render()
        ;
    });
</script>
```

8 - Changing some properties.

**Note**:  All public properties are "discoverable", this has many benefits, but for now this allows you to visit the [dermatology](http://rawgit.com/hpcc-systems/Visualization/master/demos/dermatology.html?src/chart/Column) test page to discover (and play with) a specific visualizations properties.
```html
<script>
    //  Some time later   ---
    myCol
        .orientation("vertical")
        .paletteID("Dark2")
        .render()
    ;
</script>
```

9 - Add an event handler.

**Note**:  In the future events will also be "discoverable" and will also be shown on the dermatology test page.
 
**Note II**:  The most common event is the "click" event, when fired it typically has the following params:
* row:  The entire row of data associated with the click:  ["Math", 66, 72]
* col:  The column title associated with the click:  "Year 1"
* selected:  true/false/undefined if the visualization supports a selected/deselected mode this value will be true or false.
```html
<script>
    myCol
        .on("click", function (row, col, selected) {
            alert("row:  " + JSON.stringify(row) + ", col: " + col + ", selected:  " + selected);
        })
    ;
</script>
```
10 - The final worked example can be seen here [My-first-Visualization.html](http://rawgit.com/hpcc-systems/Visualization/master/demos/wiki/My-first-Visualization.html).

You can see the sources here:  [My-first-Visualization.html](https://github.com/hpcc-systems/Visualization/blob/master/demos/wiki/My-first-Visualization.html)