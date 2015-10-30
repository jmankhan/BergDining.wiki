Endpoints will be created by supported location. Currently, only Muhlenberg Dining Services is supported with the endpoint "/berg". Applications can go to https://berg-dining.herokuapp.com/berg and request a json file with appropriate cookies. They will be able to request specific menus within the last month, but the current week's menu will be sent by default.

There will be a status parameter with values like "available", "error", "no connection", etc. to indicate any problems that might occur during the scraping process. If the Muhlenberg site undergoes significant changes, the webscraper will need to be rewritten. For this reason, each location's scraper will be its own class for convenient modularization, maintenance, and flexibility.

An example JSON string:

    {

       "status": "available",

       "menu": 

           [ "Lunch": [ {"pizza": "Chef's Table", "Week 3"}, {"soup": "Mangia Mangia", "Week 3"],

             "Dinner": [ {"pasta": "Grille", "Week 3"}, {"salad": "Noshery North", "Week 3"]

           ]

    }