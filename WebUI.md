The WebUI has two main parts, one is the constructing and sending of GraphQL-queries to the server, the other one is starting, stopping or scheduling the crawler.

## Query Editor
The Query Editor is an easy to use interface to create GraphQL queries, which can be send to the server to retrieve file metadata. The Query Editor uses filters to reduce the result set of the returned file metadata. 

[![Ooops, there should be an image :(](https://raw.githubusercontent.com/amos-project2/metadata-hub/b237ab6498a66a351661d51d6050045d9798c4c6/documentation/images/webui/QueryEditor.PNG)](https://raw.githubusercontent.com/amos-project2/metadata-hub/b237ab6498a66a351661d51d6050045d9798c4c6/documentation/images/webui/QueryEditor.PNG)

[**Video on how to use the Query Editor**](https://github.com/amos-project2/metadata-hub/raw/a0dce8044903ed1a7bcf8a977c84a38844a118a4/documentation/videos/UI-1-QueryEditor.mp4)


## Hash Query
Here you can enter a _file-hash_. If it is in the database, you get all information about that file. You get all meta-data. Also you get some information about the _path_ and the _crawl_, which scanned the file.

## GraphQL-Query
Here you can enter _GraphQL-code_ and execute it. The result is in json.

# GraphiQL
## GraphiQL-Console
Here you can use the _GraphiQL-Console_. It's a editor, where you can enter your GraphQL-code. Its highlighted.
More options you have there:
* **Get more informations about our used GraphQL-Endpoint in the Docu**. (You have to click to the Docu-Button)
* **You can re-exeucute old queries. They are cached locally on your computer.**
* **Prettify your entered GraphQL-code.**
* **Execute the GraphQL-code and get the result as json.**

More information about GraphQL and GraphiQL you can find in the [server-section](https://github.com/amos-project2/metadata-hub/wiki/Server).

# Impressions  
