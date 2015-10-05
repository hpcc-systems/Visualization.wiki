#Prerequisites
For the following examples you will need to include the framework, using one of the following:
* [CDN Server (easiest)](https://github.com/hpcc-systems/Visualization/wiki/CDN-Releases)
* [Bower Releases (intermediate)](https://github.com/hpcc-systems/Visualization/wiki/Bower-Releases)
* [GitHub Releases (intermediate)](https://github.com/hpcc-systems/Visualization/wiki/GitHub-Releases)
* [GitHub Sources (advanced)](https://github.com/hpcc-systems/Visualization/wiki/GitHub-Sources)

##Hello World
```html
<body>
    <div id="helloWorld" style="width:100%; height:100vh">
    </div>
    <script>
        require(["../src/common/TextBox"], function (TextBox) {
            new TextBox()
                .target("helloWorld")
                .text("Hello\nWorld!")
                .render()
            ;
        });
    </script>
</body>
```
## 2. A simple [Column Chart] (http://rawgit.com/Evan1415/hpcc_viz/master/HELLO_WORLD_EXAMPLES/Bar.html)
In this example we will just include a simple column chart, embedding the source data in the actual html file.  The data used illustrates the average frequency of letters that occur in a given sentence. 

``` html
<body>
<div id="ambar" style="width:100%; height:100vh">
</div>
    <script>
        require(["../src/amchart/Bar"], function (AmBar) {
            new AmBar()
                    .target("ambar")
                    .columns(["Letter", "Frequency"])
                    .data([
                        ['A', .08167],
                        ['B', .01492],
                        ['C', .02782],
                        ['D', .04253],
                        ['E', .12702],
                        ['F', .02288],
                        ['G', .02015],
                        ['H', .06094],
                        ['I', .06966],
                        ['J', .00153],
                        ['K', .00772],
                        ['L', .04025],
                        ['M', .02406],
                        ['N', .06749],
                        ['O', .07507],
                        ['P', .01929],
                        ['Q', .00095],
                        ['R', .05987],
                        ['S', .06327],
                        ['T', .09056],
                        ['U', .02758],
                        ['V', .00978],
                        ['W', .02360],
                        ['X', .00150],
                        ['Y', .01974],
                        ['Z', .00074],
                    ])
                    .render()
            ;
        });
    </script>
</body>
```
## 3. A simple [Pie Chart] (http://rawgit.com/Evan1415/hpcc_viz/master/HELLO_WORLD_EXAMPLES/Pie.html)
In this example we display the most popular operating systems in a pie chart. 
``` html
<body>
<div id="gpie" style="width:100%; height:100vh">
</div>
    <script>
        require(["../src/google/Pie"], function (GPie) {
            new GPie()
                    .target("gpie")
                    .testData()  //TODO No longer supported!!!
                    .render()
            ;
        });
    </script>
</body>
```
