The json-simple library is not really correct: According to [json.org](http://json.org), `JSONObject`s and `JSONArray`s should be subtypes of `JSONValue`s, but json-simple provides no way to easily convert from `JSONValue` to `JSONObject`.

Alternatives:
* Built-in JSON libraries
* GSON: https://github.com/google/gson
* org.json: https://github.com/stleary/JSON-java
* Jackson: https://github.com/FasterXML/jackson-databind/
* JSON-P: https://jsonp.java.net/

I think all of these can also replace the json-io library, which is only used for writing save files.

GSON and Jackson seem to be the most well-regarded libraries, with Jackson being a bit faster and GSON having a nicer API. Reading, writing, and processing JSON doesn't seem to be a task requiring high throughput for us, so I'm going with GSON.

GSON's `Gson.fromJson()` method can replace a lot of our manual deserialization and is highly customizable.