    'use strict';
    //setup 
    var Alexa = require('alexa-sdk');

      exports.handler = function(event, context, callback) {
       var alexa = Alexa.handler(event, context);
       alexa.registerHandlers(handlers);
       alexa.execute();
      };

     // ADD CONSTANTS HERE
     const languageStrings = {
          TRIP_INTRO: ["Let's go travelling!"],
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
  
      'PlanMyTrip': function () {
        //delegate to Alexa to collect all the required slot values
        delegateSlotCollection.call(this);

        // define the intro of the speechOutput
        const tripIntro_array = languageStrings.TRIP_INTRO;
        var speechOutput = randomPhrase(tripIntro_array);

        //compose speechOutput that simply reads all the collected slot values

        //travelMode is optional so we'll add it to the output
        //only when we have a valid activity
        var travelMode = isSlotValid(this.event.request, "travelMode");
        if (travelMode) {
          speechOutput += travelMode;
        } else {
          speechOutput += "You'll go ";
        }

        //Now let's recap the trip
        var fromCity=this.event.request.intent.slots.fromCity.value;
        var toCity=this.event.request.intent.slots.toCity.value;
        var travelDate=this.event.request.intent.slots.travelDate.value;

         if(!fromCity) {
            fromCity = 'Sunnyvale';
        }
        
        if(!toCity) {
            toCity = 'Seattle';
        }
        
        if(!travelDate) {
            travelDate = 'today';
        }
        speechOutput+= " from "+ fromCity + " to "+ toCity+" on "+travelDate;

        //activity is optional so we'll add it to the output
        //only when we have a valid activity
        var activity = isSlotValid(this.event.request, "activity");
        if (activity) {
          speechOutput += " to go "+ activity;
        }

        //say the results
        this.emit(":tell",speechOutput);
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
 
    function delegateSlotCollection(){
       console.log("in delegateSlotCollection");
       console.log("current dialogState: "+this.event.request.dialogState);
        if (this.event.request.dialogState === "STARTED") {
          console.log("in Beginning");
          var updatedIntent=this.event.request.intent;
          //optionally pre-fill slots: update the intent object with slot values for which
          //you have defaults, then return Dialog.Delegate with this updated intent
          // in the updatedIntent property
          this.emit(":delegate", updatedIntent);
        } else if (this.event.request.dialogState !== "COMPLETED") {
          console.log("in not completed");
          // return a Dialog.Delegate directive with no updatedIntent property.
          this.emit(":delegate");
        } else {
          console.log("in completed");
          console.log("returning: "+ JSON.stringify(this.event.request.intent));
          // Dialog is now complete and all required slots should be filled,
          // so call your normal intent handler.
          return this.event.request.intent;
        }
    }

    function isSlotValid(request, slotName) {
        var slot = request.intent.slots[slotName];
        //console.log("request = "+JSON.stringify(request)); //uncomment if you want to see the request
        var slotValue;

        //if we have a slot, get the text and store it into speechOutput
        if (slot && slot.value) {
            //we have a value in the slot
            slotValue = slot.value.toLowerCase();
            return slotValue;
        } else {
            //we didn't get a value in the slot.
            return false;
        }
    }