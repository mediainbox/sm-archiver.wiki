Uploads export to S3 and ES:

POST /:stream/export?from=:from&to=:to`

`curl -X POST "https://c3-logger-archiver-01.mediainbox.net/cadena3.mp3/export?from=1485112298677&to=1485112363001"`

Response:

`{"filename":"cadena3.mp3-1485115103061.mp3"}`

Download export to browser:

GET /:stream/export?from=:from&to=:to

`curl -X GET "https://c3-logger-archiver-01.mediainbox.net/cadena3.mp3/export?from=1485112298677&to=1485112363001"`

* GET /:stream/export/:id Returns export from S3
* DELETE /:stream/export/:id Removes export from S3 and ES
* GET /:stream/exports Returns all exportes from ES
* GET /:stream/exports?from=:from&to=:to Returns all exports from ES between :from and :to