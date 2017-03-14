# Execution Plugin 

The execution plugin is used to call beans that are configured inside Gravity, but that do not implement the Plugin interface.

+ **resource**: Name of the Bean to call.
+ **method**: Method to Call.
+ **response**: Field Name to store the Return Value.
+ **order**: Numeric value controlling the order inside the Action Chain.
+ **type**: "execute"
+ **properties**: Map of Properties to set, usually used in the parameters.
+ **parameters**: Ordered List of Parameters to pass the method.

**Example Action**
      "send-application-confirmation": {
            "name": "send-application-confirmation",
            "resource": "emailSenderAction",
            "method": "sendSecureEmail",
            "response": "emailresponse",
            "order": 2,
            "type": "execute",
            "properties": {
            	"subject":"Demo Message",
            	"bcc":"test@gmail.com",
            	"from":"test@devcentre.org",
            	"replyTo":"test@devcentre.org",
            	"host":"mail.devcentre.org",
            	"password":"notmypassword"
            },
            "parameters": [
               "subject", 
               "emailBody", 
               "email", 
               "bcc", 
               "from", 
               "replyTo",
               "host",
               "password"
            ]
         }   

# Move Plugin 

The move plugin allows you to easily move a card to a new phase.

+ **resource**: ID of the phase to move to
+ **method**: ""
+ **response**: 
+ **order**: Numeric value controlling the order inside the Action Chain.
+ **type**: "move"

**Example Action**
        "move-card":    {
          "name": "move-card",
          "resource": "current",
          "method": "",
          "response": "card",
          "order": 1,
          "type":"move"
        }

# Object Mapper Plugin 

The object mapper will create a new Object of the specified type and populate it with the specified fields from the card. This is typically used to create objects that are passed into a method that takes an object rather than primitives.

# Map Mapper Plugin 
The map mapper will create a new Map containing the specified fields from the card. This is used to create structures which can be passed to JSON or XML libraries to create messages.

# XML Plugin 
The XML Plugin is used to create XML from objects. The object may be a complex object in Java or a Map. This is usually executed prior to a HTTP call in order to generate the payload, perhaps for a SOAP call.

# Extract Variable Plugin 
The Extract Variable Plugin is a mechanism to get the value of a specific field from a complex Java object.

# Javascript Plugin 
The Javascript Plugin executes the javascript program specified, feeding it all the fields from the card.

# Spawn New Card Plugin 
The Spawn New Card plugin is used to create new cards on a different board. The new card inherits the specified fields from the parent card, and is also provided the id of the parent card. This is essentially a mechanism to create child processes.

# Persist Context to Card
The Persist Context Plugin is used to store values that have been stored in the action chain context into the card. All the fields to persist are listed.

# Create Content from Template Plugin
The Create Content from Template Plugin is a mechanism to use a template stored as a resource to generate content. The template is filled out with data from the card.
