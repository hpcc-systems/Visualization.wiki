##AMD
1 - Include the following in your html ```head``` section:
```javascript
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
2 - Add a target ```div``` to the ```body``` of your web page (Note:  The widget will automatically resize to fit this ```div```, so you will need to ensure it is not 0px height):
```javascript
<body>
...
    <div id="myViz" style="width:640px; height:480px">
    </div>
...
</body>
```
3 - Add a ```script``` section which:
* Fetches the required widget class from the server.
* Creates a new instance of the viz.
* Tell the viz where on the page it should be rendered
* Set some properties (most common are the 'columns' and 'data')
* Render the visualization
```javascript
<script>
    require(["src/chart/Column"], function (Column, Persist) {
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
##NON-AMD
_todo_

##Related
https://github.com/hpcc-systems/Visualization/wiki/Getting-Started