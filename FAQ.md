## Reusing the Marshaller
_Or how do I take control of the Visualization Placement in MY web page_

1. Create a new instance of the HipieDDL Marshaller:
     `this.marshaller = new HipieDDL.Marshaller();`

2. Initialize it with the URL to your DDL:
    `this.marshaller.url(this._url, function (response) {
        //  My DIV Creation will go here   ---
    }`
