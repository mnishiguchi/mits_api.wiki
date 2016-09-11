```
require 'open-uri'
properties = open("db/feeds/parsed_feed_example.json") { |io| io.read }
```

```
File.open("db/feeds/property.json", 'w') { |file| file.write(@property_hash.to_json) }
```