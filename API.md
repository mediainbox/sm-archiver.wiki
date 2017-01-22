* POST /:stream/export?from=:from&to=:to Uploads export to S3 and ES
* GET /:stream/export?from=:from&to=:to Download export to browser
* GET /:stream/export/:id Returns export from S3
* DELETE /:stream/export/:id Removes export from S3 and ES
* GET /:stream/exports Returns all exportes from ES
* GET /:stream/exports?from=:from&to=:to Returns all exports from ES between :from and :to