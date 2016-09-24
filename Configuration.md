Configuration file (JSON) for sm-archiver

```
{
        "master": {
                "master": "ws://master-node?password=123qwe"
        },
        "stores": {
                "s3": {
                        "enabled": true,
                        "params": {
                                "Bucket": "prod-logger"
                        }
                },
                "memory": {
                        "enabled": true,
                        "size": 3000
                },
                "elasticsearch": {
                        "enabled": true,
                        "size": 3000,
                        "host": "search-elasticsearch.us-east-1.es.amazonaws.com"
                }
        },
        "outputs": {
                "live": {
                        "enabled": true
                },
                "hls": {
                        "enabled": true
                }
        },
        "streams": ["radio1.mp3", "radio2.mp3"],
        "port": 8000,
        "pixels_per_second": 20,
        "preview_width": 1500
}
```