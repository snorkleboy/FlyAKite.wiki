```json
{
const a = {
    "events": {
        "byIds": {
            1: {
                id: 1,
                imgurl: "something.com",
                category: 2,
                Header: "come join kite community",
                description: "longest running kite organizaiton is back with 3000th anual kite convention. meet here, do this, synergize dreams and destiny.",
                startdate: 12314323425,
                enddate: 1232342345453,
                registeredUsers: 10,
                CurrentUserReg: false,
                location: {
                    areaCode: 925,
                    city: lafayette,
                }
            },
            2: {
                id: 2,
                imgurl: "something1.com",
                category: 2,
                Header: "join comon, its the kite community",
                description: "planes, trains, and kites. no planes or trains though. ",
                startdate: 2343445455,
                enddate: 3453455453,
                registeredUsers: 6,
                CurrentUserReg: true
            },
            3: {
                id: 3,
                imgurl: "something3.com",
                Header: "third kite community",
                description: "dragon kites brawl against bear kites. meet at top of tallest building by the largest mountain behind the darkest forrest.",
                startdate: 234234314323425,
                enddate: 2343242342345453,
                registeredUsers: 10,
                CurrentUserReg: false
            }
        },
        "order": [1, 4, 3, 5, 6, 7],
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
    },
    "categories": {
        1: {
            categoryid: 1,
            name: "outdoor",
        },
        2: {
            categoryid: 2,
            name: "indoor",
        }
    },
    "ui": {
        loading: "true/false",
        indexLoaded: "true/false",
    },
    "errors": {
        "login": ["Incorrect username/password combination"],
        "eventpage": ["event date cannot be blank"],
    },
    "session": {
        "currentUser": {
            id: 57,
            username: "blue_hawk",
            registeredEvents: [1, 2, 3],
            bookmarkedEvents: [2, 3, 4]
        }
    }
};
```
              