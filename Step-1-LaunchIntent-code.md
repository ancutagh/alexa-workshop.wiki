    var Alexa = require('alexa-sdk');

    exports.handler = function(event, context, callback) {
     var alexa = Alexa.handler(event, context);
     alexa.registerHandlers(handlers);
     alexa.execute();
    };
 
    // ADD CONSTANTS HERE

    var handlers = {
     'LaunchRequest': function () {
         this.emit('MyIntent');
     },

     'MyIntent': function () {
         this.emit(':tell', 'Hello World from Alexa!');
     }
     
     // ADD MORE HANDLERS HERE
    };
 
    // ADD HELPER FUNCTIONS HERE
    }