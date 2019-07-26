DashBoard Object Documentation

The grafapy DashBoard object is designed to reflect it's function in Grafana. Strictly speaking, you don't need any arguments to create a dashboard object, but you will likely wish to familiarize yourself with the constructor's optional parameters to make the most of your your DashBoards.

# DashBoard()
The constructor of your DashBoard object.

| Parameter                               | Description                                                                                                                                                           |
|-------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| title<br>    _default: title="title"_         | The title of your dashboard.                                                                                                                                           |
| uid<br>    _default: uid=None_                | Set uid in conjunction with token and url to create a dashboard object from an existing Grafana dashboard.                                                             |
| token<br>    _default: token=None_            | Necessary authentication to push DashBoard objects to Grafana. See Grafana documentation for details                                                                  |
| url<br>    _default: url=None_                | Set this equal to the existing DashBoard you wish to retrieve. Note: do not include uid in this url.                                                                   |
| JSON<br>    _default: JSON=None_              | Use this option to load a DashBoard from a JSON file. Note: not all panel types are supported by  grafapy, so not all panels will be initialized as objects. |
| panelsPerRow<br>    _default: panelsPerRow=2_ | Sets the number of panels per row in your DashBoard. All panels will be of equal length.                                                                               |