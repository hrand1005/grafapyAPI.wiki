A panel determines how a data query is portrayed in your grafana dashboard. As a result, panels are very customizable. While each type of panel has special ways it can be configured, there are some properties that all panels share. 

Contents
+ [GraphPanels](https://github.com/hrand1005/grafapyAPI/wiki/Panels#graphpanels)
   + [GraphPanel()](https://github.com/hrand1005/grafapyAPI/wiki/Panels#graphpanel)
   + [new GraphPanel Example](https://github.com/hrand1005/grafapyAPI/wiki/Panels#new-graphpanel-example)
+ [SingleStatPanels](https://github.com/hrand1005/grafapyAPI/wiki/Panels#singlestatpanels)
   + [SingleStatPanel()](https://github.com/hrand1005/grafapyAPI/wiki/Panels#singlestatpanel)
   + [valueMaps and rangeMaps](https://github.com/hrand1005/grafapyAPI/wiki/Panels#valuemaps-and-rangemaps)
      + [valueMaps example](https://github.com/hrand1005/grafapyAPI/wiki/Panels#valuemaps-example)
      + [rangeMaps example](https://github.com/hrand1005/grafapyAPI/wiki/Panels#rangemaps-example)
   + [colors](https://github.com/hrand1005/grafapyAPI/wiki/Panels#colors)
      + [colors example](https://github.com/hrand1005/grafapyAPI/wiki/Panels#colors-example)
+ [MathStatPanels](https://github.com/hrand1005/grafapyAPI/wiki/Panels#mathstatpanels)
   + [MathStatPanel()](https://github.com/hrand1005/grafapyAPI/wiki/Panels#mathstatpanel)
   + [MathStatPanel example](https://github.com/hrand1005/grafapyAPI/wiki/Panels#mathstatpanel-example)
+ [Common Methods](https://github.com/hrand1005/grafapyAPI/wiki/Panels#common-methods)
   + [addQueries()](https://github.com/hrand1005/grafapyAPI/wiki/Panels#addqueriesqueryarray)
   + [containsHost()](https://github.com/hrand1005/grafapyAPI/wiki/Panels#containshosthostname)
   + [containsItem()](https://github.com/hrand1005/grafapyAPI/wiki/Panels#containsitemitemname)
   + [getDictionary()](https://github.com/hrand1005/grafapyAPI/wiki/Panels#getdictionary)
   + [getID()](https://github.com/hrand1005/grafapyAPI/wiki/Panels#getid)
   + [getPosition()](https://github.com/hrand1005/grafapyAPI/wiki/Panels#getposition)
   + [getQueries()](https://github.com/hrand1005/grafapyAPI/wiki/Panels#getqueries)
   + [getSize()](https://github.com/hrand1005/grafapyAPI/wiki/Panels#getsize)
   + [getTitle()](https://github.com/hrand1005/grafapyAPI/wiki/Panels#gettitle)
   + [getType()](https://github.com/hrand1005/grafapyAPI/wiki/Panels#gettype)

# GraphPanels

GraphPanels create graphs of your data, where each [Query](https://github.com/hrand1005/grafapyAPI/wiki/Queries) makes up one plot. Graph panels work well in grafana because they can show a user multiple queries at once over a time period of their choice, which can be selected at the top right corner of a dashboard:
![alt text](https://raw.githubusercontent.com/hrand1005/grafapyAPI/master/pictures/dashboardTopRight.png "time select")

## GraphPanel()

The constructor of your GraphPanel object.

|Parameters/Defaults|Description|
|---|---|
|title <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_title="title"_| The title of your panel.|
|queryArray <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_queryArray=None_| A list of [Query objects](https://github.com/hrand1005/grafapyAPI/wiki/Queries) to be displayed.|
|yAxesLeftMinMax <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_yAxesLeftMinMax=None_| Two item array to set respective min/max values at the left hand side of your graph.|
|JSON <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_JSON=None_| String argument for initializing panel with a json.|
|absLink <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_absLink=None_| String for bsolute link that can be accessed by clicking on this panel.|
|units <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_units=None_| String of a supported unit type in grafana, as would appear in your dashboard's json under a panel's 'format' key. Note that the unit name found in the dashboard's json does not always match the name shown in the grafana application. See [units](https://github.com/hrand1005/grafapyAPI/wiki/Panels#units) for details.|

NOTE: If you provide a JSON argument, your panel will be initialized from the JSON, and not from your other arguments, although you may be able to add more Queries later with [addQueries()](https://github.com/hrand1005/grafapyAPI/wiki/Panels#addqueriesqueryarray).

### new GraphPanel example

Given a DashBoard 'd' and Queries 'q' and 'q1'...
```python
myPanel = GraphPanel(title="New GraphPanel", queryArray=[q, q1], yAxesLeftMinMax=[0, 100], absLink="exampleURL", units="decbytes")
d.addPanels([myPanel])
```
For more concrete applications, see our [examples](https://github.com/hrand1005/grafapyAPI/tree/master/examples).

# SingleStatPanels

SingleStatPanels show a particular piece of data, and can only display one [Query](https://github.com/hrand1005/grafapyAPI/wiki/Queries) at a time. SingleStatPanels are also quite customizable. They can change color, have special values mapped to text, sparklines (a small graphical depiction of recent changes in data), and absolute links to other grafana dashboards. 

## SingleStatPanel()

The constructor of your SingleStatPanel object.

|Parameters/Defaults|Description|
|---|---|
|title<br> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_title="title"_| The title of your panel|
|queryArray<br> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_queryArray=None_|A list of [Query objects](https://github.com/hrand1005/grafapyAPI/wiki/Queries) to be displayed. Note that SingleStatPanels can only display one Query at a time!|
|valueMaps<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_valueMaps=None_| An array of dictionaries that maps certain values to text in your panel. See [valueMaps and rangeMaps](https://github.com/hrand1005/grafapyAPI/wiki/Panels#valuemaps-and-rangemaps) for details.|
|rangeMaps<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_rangeMaps=None_| An array of dictionaries that maps ranges of values to text in your panel. See [valueMaps and rangeMaps](https://github.com/hrand1005/grafapyAPI/wiki/Panels#valuemaps-and-rangemaps) for details.|
|fontSize<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_fontSize="100%"_| A string (with "%") defining the fontSize of your main value displayed on the SingleStatPanel. |
|prefix<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_prefix=None_| A string prefix to show up before your value in the panel.|
|postfix<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_postfix=None_| A string postfix to show up after your value in the panel.|
|colors<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_colors=None_|A list of colors that corresponds to thresholds parameters. This can be used to represent different states. Example: ["green", "yellow", "red"]<br> See our [colors example](https://github.com/hrand1005/grafapyAPI/wiki/Panels#colors-example) for details.|
|thresholds<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_thresholds=None_|A string to set to determine what ranges of values correspond to your provided colors. Should be provided with same formatting as in the thresholds field in grafana. Example: thresholds="10, 50"<br> See our [colors example](https://github.com/hrand1005/grafapyAPI/wiki/Panels#colors-example) for details.|
|units<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_units=None_|String of a supported unit type in grafana, as would appear in your dashboard's json under a panel's 'format' key. Note that the unit name found in the dashboard's json does not always match the name shown in the grafana application.|
|JSON<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_JSON=None_|String argument for initializing panel with a json.|
|decimals<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_decimals=None_|Integer argument to set the number of decimals displayed in your panel|
|sparkline<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_sparkline=None_|Set to _True_ to activate the SingleStatPanel's sparklines option. INCLUDE PICTURE HERE|
|colorBackground<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_colorBackground=None_|Set to _True_ to have the _background_ of your panel change in accordance with your colors and thresholds. See our [colors example](https://github.com/hrand1005/grafapyAPI/wiki/Panels#colors-example) for details.|
|colorValue<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_colorValue=None_|Set to _True_ to have the _text_ of your panel change in accordance with your colors and thresholds. Note that if you set both colorBackground and colorValue equal to True, you won't be able to see the value! See our [colors example](https://github.com/hrand1005/grafapyAPI/wiki/Panels#colors-example) for details.|
|absLink <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_absLink=None_| String for absolute link that can be accessed by clicking on this panel.|

NOTE: If you provide a JSON argument, your panel will be initialized from the JSON, and not from your other arguments, although you may be able to add more Queries later with [addQueries()](https://github.com/hrand1005/grafapyAPI/wiki/Panels#addqueriesqueryarray).

### valueMaps and rangeMaps

valueMaps and rangeMaps convert certain values or ranges of values to text in your SingleStatPanel. They can be set to equal an array of dictionaries that details what values get mapped to text. 

#### valueMaps example:

Let's say you have an item _ICMP ping_ that returns 1 if a machine can be pinged and 0 if it's unavailable. A value map could map these values to appropriate text. To create a value map, make a list with a dictionary for each distinct mapped value with "op", "text", and "value" keys:
```python
valueMap = [{ "op": "=",
              "text": "Unreachable",
              "value": "0"},
            { "op": "=",
              "text": "Reacheable",
              "value": "1" }]
myPanel = SingleStatPanel(... valueMaps=valueMap ...)
```

#### rangeMaps example:

rangeMaps convert ranges of values to text. Suppose you have an item that returns percent of available memory on a machine, and you want to display messages about a machine's available memory. In a rangeMap, each dictionary needs a key value pair for "from", "to", and "text". You could do the following with rangeMaps:
```python
rangeMap = [{ "from": "0",
              "text": "Urgent! Low Memory",
              "to": ".1"},
            { "from": ".1",
              "text": "Low Memory",
              "to": ".3"},
            { "from": ".3",
              "text": "Average Memory Availability",
              "to": ".7"},
            { "from": ".7",
              "text": "High Memory Availability",
              "to": "1"}]
myPanel = SingleStatPanel(... rangeMaps=rangeMap ...)
```

### colors

Setting colors in SingleStatPanels can make your dashboards look prettier, but they can also be used in conjunction with thresholds in order to draw a viewer's attention to irregularities and special values. grafapy currently supports the following colors: <br>
+ red
+ blue
+ green
+ yellow
+ orange
+ purple
+ baby blue
+ grey

#### colors example:

Suppose you oversee a computer lab, and want to see which machines are currently in use. You could use colors to indicate various statuses for your machines; green is available (no logged on users), yellow is a machine with at least one user logged on, and red is a machine that's being used by four or more users. Here's how you would use grafapy to make such a panel:
```python
#order the colors from least users to most
colorList = ["green", "yellow", "red"]

#Each number in the thresholds string marks the point 
#at which the panel will change to the next color
thresholds = "1, 4"                      

#set colorBackground to True!
myPanel = SingleStatPanel(... colors=colorList, thresholds=thresholds, colorBackground=True ...)
```
To see completed code utilizing colors and thresholds, check out our [examples](https://github.com/hrand1005/grafapyAPI/tree/master/examples).

# MathStatPanels

The MathStatPanel class (type: "blackmirror1-singlestat-math-panel") is a child of SingleStatPanel. It looks almost identical to a SingleStatPanel, but it can show values that are the result of a mathematical operation performed on multiple [Queries](https://github.com/hrand1005/grafapyAPI/wiki/Queries). 

## MathStatPanel()
The constructor for your MathStatPanel object. This constructor supports all of the arguments found in [SingleStatPanel()](https://github.com/hrand1005/grafapyAPI/wiki/Panels#singlestatpanel) plus the _math_ parameter:

|Parameters/Defaults|Description|
|---|---|
|math<br> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_math=""_|String argument that performs an operation on the panel's Queries, using each Query's alias as a variable name.|

### MathStatPanel example

Suppose you oversee various computer labs, and want to be able to see how many users are logged in for each. Here's how you could create a MathStatPanel to find the total number of logged in users for a lab, given an array of host names called 'lab':
```python
queries = []
math = ""
for host in lab:
   q = Query(host, "Number of logged in users", alias=host)
   queries.append(q)
   math = host + "+"
myPanel = MathStatPanel(title="Logged in users for group1", math=math[:-1], postfix=" user(s)", queryArray=queries)
```
See our [examples](https://github.com/hrand1005/grafapyAPI/tree/master/examples) for more on MathStatPanels.

# Common methods

The following methods can be called on any panel object. 

## addQueries(queryArray)

|Parameters/Defaults|Description|
|---|---|
|queryList| List of [Query objects](https://github.com/hrand1005/grafapyAPI/wiki/Queries) to be added to your panel|

This method is an alternative to providing queries in your panel's constructor. 

## containsHost(hostName)

|Parameters/Defaults|Description|
|---|---|
|hostName| Name of host. If found in the panel's queries, returns True. Else returns False|

## containsItem(itemName)

|Parameters/Defaults|Description|
|---|---|
|itemName| Name of item. If the item is found in the panel's queries, returns True. Else returns False|

## getDictionary()

|Parameters/Defaults|Description|
|---|---|
|None|Returns panel's underlying dictionary in python format|

This method can be used by a user to manually make changes to a panel object at the low level in python.

## getID()

|Parameters/Defaults|Description|
|---|---|
|None|Return's panels id|

Panels that have been added to a dashboard will be assigned an ID between 0 and the number of total panels in the dashboard. 

## getPosition()

|Parameters/Defaults|Description|
|---|---|
|None|Returns a list [x, y] of the panel's coordinates in a dashboard.|

## getQueries()

|Parameters/Defaults|Description|
|---|---|
|None|Returns a list of the panel's [Query objects](https://github.com/hrand1005/grafapyAPI/wiki/Queries).|

## getSize()

|Parameters/Defaults|Description|
|---|---|
|None|Returns a list of this panel's size [height, width].|

Grafapy sets panel's sizes according to the arguments provided in their dashboard. See 'panelsPerRow' and 'panelHeight' in [DashBoard()](https://github.com/hrand1005/grafapyAPI/wiki/DashBoards#dashboard).

## getTitle()

|Parameters/Defaults|Description|
|---|---|
|None|Returns this panel's title.|

## getType()

|Parameters/Defaults|Description|
|---|---|
|None|Returns this panel's type.|