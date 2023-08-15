The Caf App's API can be used (with limits) for other projects.  This documentation details the different endpoints and methods that can be used.  The root URL for all endpoints is `https://thecaf.app/api`.

***

# `GET /api/caf`
Gets the food in the caf for the day as a list of meals and their times.
  
### Query options
| query  | type     | description               | default | optional |
|--------|----------|---------------------------|---------|----------|
| shim   | `Bool`   | use fake data for testing | `false` | yes      |

### Response
```js
{
  date: Date,
  meals: [{
    name: String,
    start: Date,
    end: Date,
    times: String,
    menu: [
      String
    ]
  }]
}
```

# `GET /api/leaderboard`
Gets a list of the top users sorted by points (number of reviews * 10).
  
### Response
```js
{
  leaderboard: [{
    name: String,
    points: Number,
    uid: String
  }]
}
```