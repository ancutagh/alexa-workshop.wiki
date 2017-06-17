`var Alexa = require('alexa-sdk');`

 `exports.handler = function(event, context, callback) {`
     `var alexa = Alexa.handler(event, context);`
     `alexa.registerHandlers(handlers);`
     `alexa.execute();`
 `};`
 
 `// ADD CONSTANTS HERE`

 `var handlers = {`
     `'LaunchRequest': function () {`
         `this.emit('MyIntent');`
     `},`

     `'MyIntent': function () {`
         `// this.emit(':tell', 'Hello World from Alexa!');`
         `this.emit(':ask', "Do you want to hear a fact, a joke or plan your trip?", "Fact or joke or plan your trip?");`

     `},`
     
     `// ADD MORE HANDLERS HERE`

    `/*`
  `Alexa, ask <invocation_name> for a fact`
  `Alexa, ask <invocation_name> to tell me a fact`
  `*/`
 `'FactIntent' : function () {`
       `this.emit(':tell', 'Singing in the rain');`
 `},`

  `/*`
   `Alexa, ask <invocation_name> for a joke`
   `Alexa, ask <invocation_name> to tell me a joke`
  `*/`
 `'JokeIntent' : function () {`
       `this.emit(':tell', 'Chuck Norris calls David Guetta and asks him: David, what do you mean by the world is mine?');`
  `},`

    `'Unhandled': function() {`
           `this.emit(':ask', 'Sorry, I didn\'t get that. Try asking.', 'Try asking.');`
   `}`
 `};`
 
 `// ADD HELPER FUNCTIONS HERE`