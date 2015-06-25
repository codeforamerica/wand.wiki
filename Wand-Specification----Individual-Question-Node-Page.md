**NOTE:** This is a pre-alpha specification and is highly likely to change over time!

### ABOUT

This document lays out the specification requirements for building an individual node in a wizard workflow.

### FIELDS

+ ID [Integer] - A unique ID for this node
+ Tile [String] - The title of the node.
+ Content [?] - The page content for the node. We are still working to determine how this should be formatted.
+ Type [String] - The type of the node. This will control how the page is rendered.
+ Permalink - A permalink to this particular node, which should have all of the history for the node encoded
+ Triggers [Array[Object]] - a trigger encodes information about how to proceed down with the wizard on the way forward. In the future, we want triggers to be able to talk to third-party services, etc.

### EXAMPLE WAND SPECIFICATION

Still in development
