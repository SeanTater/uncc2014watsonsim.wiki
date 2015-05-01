Watsonsim can also use a few features that we don't include on the front page, mostly in order to make installation less daunting:


- For Bing web search
  - copy config.properties.sample to config.properties
  - [Create an Azure account and sign up for Bing](https://datamarket.azure.com/dataset/bing/search), put the [API key](https://datamarket.azure.com/account/keys) the right variable in the config.
- For Google web search (which is disabled currently, so this is optional and will not (yet) be used)
  - Make a new [Google cloud app](https://cloud.google.com/console), and put the name in the config
    - Enable the Custom Search API, create a server public API key, and paste it into the config
  - Make your own [custom search engine](https://www.google.com/cse/create/new)
    - Choose "Search any site" (but you have to pick a domain, maybe wikipedia.org would be good)
    - Edit the custom search you just made. In "Sites to search", change "Search only included sites" to "Search the entire web but emphasize included sites"
    - Get the search engine ID, put it in the config