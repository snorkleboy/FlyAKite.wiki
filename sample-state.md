```javascript
{
    "events": {
      1: {
        id:1,
        imgurl: "something.com",
        img2url: "something.com",
        category: 2,
        descriptionintro: "come join kite community",
        descriptionfull:  "longest running kite organizaiton is back with 3000th anual kite convention. meet 
                            here, do this, synergize dreams and destiny.",
        startdate: 12314323425,
        enddate: 1232342345453,
        registeredusers:[1,2,3,4,5,6],
      },
      2: {
        id:2,
        imgurl: "something1.com",
        img2url: "something2.com",
        category: 2,
        descriptionintro: "join comon, its the kite community",
        descriptionfull:  "planes, trains, and kites. no planes or trains though. ",
        startdate: 2343445455,
        enddate: 3453455453,
        registeredusers:[1],
      },
      3: {
        id:3,
        imgurl: "something3.com",
        img2url: "something3.com",
        descriptionintro: "third kite community",
        descriptionfull:  "dragon kites brawl against bear kites. meet at top of tallest building by the 
                           largest mountain behind the darkest forrest.",
        startdate:234234314323425,
        enddate: 2343242342345453,
        registeredusers:[3,4,5,6],
      }
    },
    "users": {
      11: {
        id: 11,
        username: "blue_macaw",

      },
      23: {
        id: 23,
        username: "blue_parakeet",
      },
      25: {
        id: 25,
        username: "blue_toucan",
      }
    }
  },
  "categories":{
       1:{
           categoryid:1,
           name: "outdoor",
           "//total events under this category,"
         },
       2:{
           categoryid:2,
           name: "indoor",
          " //total events under this category,"
         }
   },
//probably bonus
  "tags":{
        1:{
            tagid: 1,
            name: "flyakite",
            "//total under this tag,"
           },
        2:{
            tagid: 2,
            name: "toogoodtobetrue",
            "//total under this tag,"
           }
   },
//end bonus

  "ui": {
    loading: "true/false,"
    indexLoaded: "true/false'
    selected: [1,2,3,4,5,6],
    

  },
  "errors": {
    "login": ["Incorrect username/password combination"],
    "eventpage": ["event date cannot be blank"],
  },
  "session": {
    "currentUser": {
      id: 57,
      username: "blue_hawk",
      registeredEvents: [1,2,3]
      bookmarkedEvents:[2,3,4]
    }
  }
}
```

    store.ui.selected are event ids. if someone searches for event matching to name dragon and in outdoor, 
    replace the state.ui.selected slice with the result of filtering of state.events for those in 
    outdoor category whose name has dragon. This way we wont requery for the index every time someone does a 
    search or goes back a page from a search "

    store.ui.loadedindex is to store whether or not the user has made an initial load of the index, so that if 
    someone goes to an event show page and back to the index there will be an easy way to know if the user has 
     a a full list of events. 

    - alternitevely I could do store and send over lengths of some tables so my front end would be able to have 
      something to check against, or I could have my front end send over a length of what the front end has as 
       a parameter to the back end so that it wont hit the database if the front/back lengths match. 
              