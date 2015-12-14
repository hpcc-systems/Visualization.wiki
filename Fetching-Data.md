#Fetching Data
_This page is focused on fetching data from the HPCC Platform_
##Fetching from a Workunit Result
```javascript
require(["src/marshaller/HTML"], function (DataFactory, HTML) {
    var marshaller = new HTML()
         .target("#div-id)
         .ddlUrl("http://localhost:8010/WsWorkunits/WUResult.json?Wuid=W20151027-101517&ResultName=lrenn_choroweight_Comp_Ins002_DDL&Widget=ResultWidget")
          .render();

});
```
##Fetching from a Roxie Service
_todo_
##Proxies
_todo_
