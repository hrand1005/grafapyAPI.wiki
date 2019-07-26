DashBoard Object Documentation

The grafapy DashBoard object is designed to reflect it's function in Grafana. Strictly speaking, you don't need any arguments to create a dashboard object, but you will likely wish to familiarize yourself with the constructor's optional parameters to make the most of your your DashBoards.

# DashBoard()
The constructor of your DashBoard object.

| Parameter                               | Description                                                                                                                                                           |
|-----------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| title<br>    _default: title="title"_         | the title of your dashboard                                                                                                                                           |
| uid    default: uid=None                | set uid in conjunction with token and url to create a dashboard object from an existing grafana dashboard                                                             |
| token    default: token=None            | necessary authentication to push  DashBoard objects to Grafana see Grafana documentation for details                                                                  |
| url    default: url=None                | set this equal to the existing  DashBoard you wish to retrieve Note: do not include uid in this url                                                                   |
| JSON    default: JSON=None              | use this option to load in a  DashBoard from a JSON file. Note that not all panel types are supported by  grafapy, so panel objects may not be initizalized correctly |
| panelsPerRow    default: panelsPerRow=2 | sets the number of panels per row in  your DashBoard all panels will be of equal length                                                                               |