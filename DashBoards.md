DashBoard Object Documentation

#### Methods

+ [DashBoard()](https://github.com/hrand1005/grafapyAPI/wiki/DashBoards#dashboard)
   + [uid example](https://github.com/hrand1005/grafapyAPI/wiki/DashBoards#uid-example)
   + [json example](https://github.com/hrand1005/grafapyAPI/wiki/DashBoards#json-example)
   + [new DashBoard example](https://github.com/hrand1005/grafapyAPI/wiki/DashBoards#new-dashboard-example)
+ [addPanels()](https://github.com/hrand1005/grafapyAPI/wiki/DashBoards#addpanelspanelarray)
+ [exportToJSON()](https://github.com/hrand1005/grafapyAPI/wiki/DashBoards#exporttojson)
+ [getPanels()](https://github.com/hrand1005/grafapyAPI/wiki/DashBoards#getpanels)
+ [push()](https://github.com/hrand1005/grafapyAPI/wiki/DashBoards#pushposturlnone)
+ [removePanelsByHost](https://github.com/hrand1005/grafapyAPI/wiki/DashBoards#removepanelsbyhosthostnamearray)
+ [removePanelsByItem](https://github.com/hrand1005/grafapyAPI/wiki/DashBoards#removepanelsbyitemitemnamearray)
+ [removePanelsByTitle](https://github.com/hrand1005/grafapyAPI/wiki/DashBoards#removepanelsbytitletitlearray)
+ [rename()](https://github.com/hrand1005/grafapyAPI/wiki/DashBoards#renametitle)

The grafapy DashBoard object is designed to reflect it's function in Grafana. Strictly speaking, you don't need any arguments to create a dashboard object, but you will likely wish to familiarize yourself with the constructor's optional parameters to make the most of your your DashBoards.

# DashBoard()
The constructor of your DashBoard object.

|Parameters/Defaults| Description|                                                                                           
|-------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| title<br>  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_title="title"_        | The title of your dashboard.                                                                                                                                           |
| uid<br>    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_uid=None_                | Set dashboard uid in conjunction with token and url to create a dashboard object from an existing Grafana dashboard.|
| token<br>    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_token=None_            | Necessary authentication to push DashBoard objects to Grafana. See [Grafana how-to](https://grafana.com/docs/tutorials/api_org_token_howto/) for details.|
| url<br>    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_url=None_                | Set this equal to the existing DashBoard you wish to retrieve or the url you wish to post to. Do not include uid in this url. Note that a post URL can also be set in the [push() method](https://github.com/hrand1005/grafapyAPI/wiki/DashBoard-Object#pushposturlnone)|
| JSON<br>    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_JSON=None_              | Use this option to load a DashBoard from a json file. Note: not all panel types are supported by  grafapy, so not all panels will be initialized as objects. |
| panelsPerRow<br>    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_panelsPerRow=2_ | Sets the number of panels per row in your DashBoard. All panels will be of equal length.|
| panelHeight<br>   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_panelHeight=8_ | Sets the height for the panels in your DashBoard. All panels will be of equal height.|

NOTE: If a uid is set, a DashBoard object will be initialized using provided token and url to retrieve an existing Grafana dashboard. uid, token and url must all be set to do this! If no uid is set, the DashBoard may be initialized with a json file by setting the JSON parameter. If neither uid or JSON are set, then a new DashBoard will be created with the other optional arguments. 
### uid example
Make sure uid, token, and url are set. Here's what initializing a DashBoard with this url would look like:
FULL URL = https://example/api/dashboards/uid/pCtyz4HZk
```python
url = https://example/api/dashboards/uid/
uid = pCtyz4HZk
retrievedDash = DashBoard(url=url, uid=uid, token=token)
```
### json example
You need only ensure that JSON is set to equal a json string.
```python
path = "/tmp/dashboard.json"
jDash = open(path)
JSON = jDash.read()
jDash.close()
jsonDash = DashBoard(JSON=JSON, token=token)
```
NOTE: While token is not a required argument, it is necessary for pushing your dashboard to grafana.

### new DashBoard example
You _could_ create a new DashBoard object with no arguments at all. But a typical use might look like this:
```python
newDashBoard = DashBoard(title="My Dash", token=token, panelsPerRow=8, panelHeight=6)
```
NOTE: Grafana's dashboards are 24 units wide. For this reason, having panelsPerRow equal a factor of 24 makes it easier to modify a dashboard later in the Grafana application. Editing panels of other lengths can cause spacing issues.

# addPanels(panelArray)

|Parameters/Defaults|Description|
|---|---|
|panelArray| A list of [panel objects](https://github.com/hrand1005/grafapyAPI/wiki/Panels) to be added to your dashboard. 

_addPanels()_  adds a list supported panel objects to your DashBoard. It does this by adding the uniformly sized panels (set by panelsPerRow and panelHeight DashBoard arguments) in order, from left to right. It also assigns each panel an ID. The panel IDs range from 0 (the first panel in the top left corner of your DashBoard) to numberOfPanels - 1 (bottom-right panel id).

### addPanels example
```python
d = DashBoard()
panel1 = GraphPanel()
panel2 = SingleStatPanel()
panel3 = MathStatPanel()
d.addPanels(["panel1", "panel2", "panel3"])
```

# exportToJSON()

|Parameters/Defaults|Description|
|---|---|
|None|returns this DashBoard in a json string|

Returns a json string of this DashBoard, compatible with grafana. This can be useful for exporting/importing DashBoards in grafana from JSON files.

# getPanels()

|Parameters/Defaults|Description|
|---|---|
|None|Returns a list of [supported panels](https://github.com/hrand1005/grafapyAPI/wiki/Panels) contained within the DashBoard object|

### getPanels example
Simply call this method on an existing DashBoard object to get a list of panels.
```python
myPanels = myDash.getPanels()
if len(myPanels)==0:
   print("This DashBoard has no Panels! :(")
else:
   print("This Dashboard has Panels! :)")
```

# push(postURL=None)

|Parameters/Defaults|Description|
|---|---|
|postURL <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_postURL=None_| Address where your DashBoard will be posted. If not provided, this parameter gets set to equal the [url provided in the DashBoard constructor](https://github.com/hrand1005/grafapyAPI/wiki/DashBoard-Object#dashboard).|

This method pushes your DashBoard to grafana. A url must be set either through the [DashBoard's constructor](https://github.com/hrand1005/grafapyAPI/wiki/DashBoard-Object#dashboard) or this method's argument in order to push to grafana. If the pushed DashBoard matches title/uid of an existing DashBoard, the existing DashBoard will be overwritten.

# removePanelsByHost(hostNameArray)

|Parameters/Defaults|Description|
|---|---|
|hostNameArray| A list of host names|

Removes all panels with the given host names from the DashBoard. This method causes the panels in the DashBoard to be reorganized so that no gaps in the panel layout. If no such host names are found in the dashboard's panels, prints the following:
```python
"No panels with those hosts found in your dashboard!"
```

# removePanelsByItem(itemNameArray)

|Parameters/Defaults|Description|
|---|---|
|itemNameArray| A list of item names|

Removes all panels with the given item names from the DashBoard. This method causes the panels in the DashBoard to be reorganized so that there are no gaps in the panel layout. If no such item names are found in the dashboard's panels, prints the following:
```python
"No panels with those items found in your dashboard!"
```

# removePanelsByTitle(titleArray)

|Parameters/Defaults|Description|
|---|---|
|titleArray| A list of title names|

Removes all panels with the given title names from the DashBoard. This method causes the panels in the DashBoard to be reorganized so that there are no gaps in the panel layout. If no such title names are found in the dashboard's panels, prints the following: 
```python
"No panels with those titles found in your dashboard!"
```

# rename(title)

|Parameters/Defaults|Description|
|---|---|
|title| The title you wish to give your DashBoard|

Changes your DashBoard's title to the provided string.
