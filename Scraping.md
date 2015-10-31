We will use the [JSoup library](http://jsoup.org/), a popular html parsing library in Java. It will make a connection to a specified (currently just the Muhlenberg Dining Services), collect the html data, and return it to this server.

Once the html has been received, we can use JSoup to parse through to just the data we care about,and organize it with JSON. Currently, the data is ordered week>day>meal>station. Since this follows the general structure of our display, we will maintain this structure.

This JSON String will be sent to the mobile application via HTTP to display to the user. One month's worth of menus will be saved and then discarded. If it is possible to access a monthly menu for Berg Dining, that will be done instead of the weekly menu.

See [Endpoints](https://github.com/jmankhan/BergDining/wiki/Endpoints) for more details