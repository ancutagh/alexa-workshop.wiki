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
         //this.emit(':tell', 'Hello World from Alexa!');

         this.emit(':ask', "Do you want to hear a fact, a joke or plan your trip?", "Fact or joke or plan your trip?");
      },
     
      // ADD MORE HANDLERS HERE, do not forget to add comma ","

     'Unhandled': function() {
           this.emit(':ask', 'Sorry, I didn\'t get that. Try asking.', 'Try asking.');
     }
    };
 
    // ADD HELPER FUNCTIONS HERE
  }