DashBoard Object Documentation

The grafapy DashBoard object is designed to reflect it's function in Grafana. Strictly speaking, you don't need any arguments to create a dashboard object, but you will likely wish to familiarize yourself with the constructor's optional parameters to make the most of your your DashBoards.

# DashBoard()
The constructor of your DashBoard object.

|Parameters/Defaults| Description|                                                                                           
|-------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| title<br>  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_title="title"_        | The title of your dashboard.                                                                                                                                           |
| uid<br>    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_uid=None_                | Set uid in conjunction with token and url to create a dashboard object from an existing Grafana dashboard.|
| token<br>    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_token=None_            | Necessary authentication to push DashBoard objects to Grafana. See Grafana documentation for details.|
| url<br>    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_url=None_                | Set this equal to the existing DashBoard you wish to retrieve. Note: do not include uid in this url.|
| JSON<br>    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_JSON=None_              | Use this option to load a DashBoard from a json file. Note: not all panel types are supported by  grafapy, so not all panels will be initialized as objects. |
| panelsPerRow<br>    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_panelsPerRow=2_ | Sets the number of panels per row in your DashBoard. All panels will be of equal length.|
| panelHeight<br>   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_panelHeight=8_ | Sets the height for the panels in your DashBoard. All panels will be of equal height.|

Note: If a uid is set, a DashBoard object will be initialized using provided token and url to retrieve an existing Grafana dashboard. uid, token and url must all be set to do this! If no uid is set, the DashBoard may be initialized with a json file by setting the JSON parameter. If neither uid or JSON are set, then a new DashBoard will be created with the other optional arguments. See grafapyAPI/examples for details.