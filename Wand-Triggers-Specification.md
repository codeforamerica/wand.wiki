A trigger encodes information about how to proceed down with the wizard on the way forward. It is in the form of an array of objects. In the future, we want triggers to be able to talk to third-party services, etc.

### TRIGGER SPECIFICATION FIELDS

#### Type "pickOne"

+ `content [string]` - The label of the button (Assumes, of course, that the trigger is displayed in the form of a button.)
+ `target [string]` - The ID of the node that should be displayed when you click on a button. (Assuming the trigger is displayed in the form of a button.)
+ `new-window [boolean]` - If true, open step in new window. Defaults to false.
+ `is-visibile? [expression?]` - Maybe a dynamic expression that can be evaluated on the fly? Could we use the result of an API to show this or not? 