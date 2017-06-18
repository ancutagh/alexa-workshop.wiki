    // setup 
    var Alexa = require('alexa-sdk');
 
      exports.handler = function(event, context, callback) {
       var alexa = Alexa.handler(event, context);
       alexa.registerHandlers(handlers);
       alexa.execute();
      };
 
     // ADD CONSTANTS HERE
     const languageStrings = {
              FACTS: [
                  'A year on Mercury is just 88 days long.',
                  'Fact 2'
              ],
              JOKES: [ // jokes from http://www.funology.com/outer-space-jokes/
                  'What is a spaceman’s favorite chocolate?<break time=\"1s\"/> A marsbar!',
                  'Joke 2'
              ]
     };

     var handlers = {
         'LaunchRequest': function () {
         this.emit('MyIntent');
     },
     
     'MyIntent': function () {
         this.emit(':ask', "Do you want to hear a fact, a joke or plan your trip?", "Fact or joke or plan your trip?");
     },
     
      /*
      Alexa, ask <invocation_name> for a fact
      Alexa, ask <invocation_name> to tell me a fact
      */
     'FactIntent' : function () {
       const facts_array = languageStrings.FACTS;
       this.emit(':tell', randomPhrase(facts_array));
      },

      /*
       Alexa, ask <invocation_name> for a joke
       Alexa, ask <invocation_name> to tell me a joke
      */
     'JokeIntent' : function () {
       const jokes_array = languageStrings.JOKES;
       this.emit(':tell', randomPhrase(jokes_array));
      },
  
     'Unhandled': function() {
       this.emit(':ask', 'Sorry, I didn\'t get that. Try asking.', 'Try asking.');
      }
     };

    
     // ADD HELPER FUNCTIONS HERE
     function randomPhrase(myData) {
       // the argument is an array [] of words or phrases
       var i = 0;
       i = Math.floor(Math.random() * myData.length);
       return(myData[i]);
     }
