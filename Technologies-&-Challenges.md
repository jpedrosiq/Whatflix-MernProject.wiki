**Backend: Node, MongoDB, OMDb API, Express**

Node.js makes it easy to allow multiple events to occur concurrently by utilizing Javascript's asynchronicity. So using node will be essential for being able to filter movies by each option the user selects. Node will be used to configure the app's server.

MongoDB is a document-based NoSQL database that is scalable and flexible. That being said, it would be the best and most practical option when it comes to seeding our database. Since NoSQL databases are distributed, which means they are collections of multiple, logically interrelated databases, it will be helpful in terms of associations.

OMDb API is a RESTful web service to obtain movie information, which will be a great help when it comes to seeding our database.

Express is a web application framework for Node that will be used in this project to write handlers to respond to different HTTP verb requests at different URL paths.

**Frontend: Axios, React and Redux**

Axios will be used to make frontend AJAX calls, this means that it will be possible to make XMLHttp Requests from the browser or HTTP requests from the Node environment.

React and Redux will be used to render each component of the website, at every request to filter the movies.


**Technical Challenges**

* Seeding our database with at least 100 movies, in which each one will have multiple information, such as director, producer, year, casting, amongst others, and that is the reason for using OMDb API for this project.
* Finding the most practical way to display which streaming services to watch are available for each movie.
* parsing through data form mongoDB
* gathering data to display on webpage
* figuring out a way to quickly search through database of movies