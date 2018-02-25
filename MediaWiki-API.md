During our project, we had to dig texts out of targeted Wikipedia articles.
In order to do that, using MediaWiki API is a good choice.

The MediaWiki action API is a web service that provides convenient access to wiki features, data, and meta-data over HTTP, via a URL usually at api.php. Clients request particular "actions" by specifying an action parameter, mainly action=query to get information. It was known as the MediaWiki API, but there are now other web APIs available that connect to MediaWiki such as RESTBase and the Wikidata query service.

The actions we need to perform here is only getting texts from a Wikipedia article.

## GETTING TEXT FROM A WIKIPEDIA ARTICLE USING MEDIAWIKI ACTION API.

### 1 - GETTING THE JSON 

`https://fr.wikipedia.org/w/api.php?action=parse&page=art&format=json`

Here, are several options : 

_action_ : Parses content and returns parser output.

_page_ : Name of the page we want to extract texts from.

_format_ : HTML by default. We can also get the data formatted in JSON by specifying we want the json format (such as in the exemple).

Here is the result of the HTML request on the built URL : 

![Exemple with 'art'.](http://image.noelshack.com/fichiers/2018/08/7/1519560571-art.jpg)

### 2 - GETTING THE JSON 

As an HTLM page, we only have to get the data using input methods in JAVA.

### 3 - PARSING THE JSON 

First : let's remember the definition of a JSON format.

> What Is JSON? JSON is short for JavaScript Object Notation, and is a way to store information in an organized, easy-to-access manner.

Thus, by the organized property of JSON, we can easily read the "text" value.
We get then an HTML version of the article we will have to convert into text with functions, retrieving only text.

We have multiple choice : 

1. String strippedText = htmlText.replaceAll("(?s)<[^>]*>(\\s*<[^>]*>)*", " ");
2. HtmlToPlainText​() from Jsoup
3. Using javax.swing.text.html.HTMLEditorKit

The wisest choice here is to use the Jsoup OpenSource Package.


## ALTERNATIVE SOLUTIONS

Using the MediaWiki API could be interesting to expand our solution and having multiple possibilities with Wikipedia.
If we only want to extract text, we can use a wget script.
This will download an HTML version of the Wikipedia page and thus, we will be able to perform parsing.
Another good ace in the hole is the possibility to expand this solution to multiple information sources and not only Wikipedia.