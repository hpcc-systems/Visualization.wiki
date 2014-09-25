## Reusing the Marshaller
_Or how do I take control of the Visualization Placement in MY web page_

1. Create a new instance of the HipieDDL Marshaller:
```
     this.marshaller = new HipieDDL.Marshaller();
```
2. Initialize it with the URL to your DDL:
```
    this.marshaller.url(this._url, function (response) {
        //  My DIV Creation will go here   ---
    }
````
3. Create your own DIV elements and place the HipieDDL created widgets within them:
```
            for (var key in context.marshaller.dashboards) {
                var dashboard = context.marshaller.dashboards[key];
                for (var key2 in dashboard.visualizations) {
                    var visualization = dashboard.visualizations[key2];
                    if (visualization.widget) {
                        var width = 640, height = 480;
                        var myDiv = document.createElement("DIV");
                        myDiv.setAttribute("style", "width: " + width + "px;height: " + height + "px;");
                        myDiv.setAttribute("display", "inline-block");
                        document.getElementById("htmlMarshaller").appendChild(myDiv);
                        visualization.widget
                            .pos({ x: width / 2, y: width / 2 })
                            .size({ width: width, height: height })
                            .target(myDiv)
                            .render()
                        ;
                    }
                }
            }
```
4. Kick start the whole DDL process, by fetching the default data:
```
            for (var key in dashboard.datasources) {
                dashboard.datasources[key].fetchData({}, true);
            }
```
