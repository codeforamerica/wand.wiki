**NOTE:** This is a pre-alpha specification and is highly likely to change over time!

### ABOUT

This document lays out the specification requirements for building an individual node in a wizard workflow.

### FIELDS

+ `id [Integer]` - A unique ID for this node
+ `title [String]` - The title of the node.
+ `content [?]` - The page content for the node. We are still working to determine how this should be formatted.
+ `type [String]` - The type of the node. This will control how the page is rendered.
+ `permalink` - A permalink to this particular node, which should have all of the history for the node encoded
+ `triggers [Array[Object]]` - a trigger encodes information about how to proceed down with the wizard on the way forward. ([View the specification](https://github.com/codeforamerica/wand/wiki/Wand-Triggers-Specification).) In the future, we want triggers to be able to talk to third-party services, etc.

### EXAMPLE WAND SPECIFICATION

(Still in development. Feedback welcome.)

```
[
  {
    "id":0,
    "title": "Some Title",
    "content": "Do you want a thing or another thing?",
    "type": "pickOne",
    "triggers": [
      {
        "content":"A thing",
        "target":1
      },
      {
        "content":"Another thing",
        "target":"FART"
      }
    ]
  },
  {
    "id":1,
    "title": "Another Title",
    "content": "You are on another page.",
    "type": "pickOne",
    "triggers": []
  },
  {
    "id":"FART",
    "title": "Third Title",
    "content": "You are on yet another third page again.",
    "type": "pickOne",
    "triggers": []
  }
]
```

