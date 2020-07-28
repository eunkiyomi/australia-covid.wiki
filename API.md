Query to http://[api-url]/data

It uses GraphQL https://graphql.org/learn/

```
type Query {
  source: [Source]
  case: [Case]
}

type Source {
  location: Coordinate
  dates: [DateRange]
  immediate: Boolean
  id: ID
}

type Coordinate {
  latitude: Float
  longitude: Float
}

type DateRange {
  start: Datetime // RFC3309 representation
  end: Datetime
}

type Case {
  postcode: Int
  date: Date
}
```


POST DATA:
```
query {
  source {
    location // coordinate 
    dates // date range
    immediate // boolean value. if true, If someone has been to the location during the time and date he/she should immediately self-isolate and get tested. 
  }
  case {
    postcode // ex) 2121
    date // only date
  }
}
```

RESPONSE:
```
"data": {
  "source": [
    {
    "location": {
      "latitude": -33.9220935
      "longitude": 151.0271059
    },
    "dates": [
      {
        "start": "2020-07-16T18:30:00+10:00", 
        "end": "2020--7-16T19:30:00+10:00"  
      }
    ],
    "immediate": true
    "id": "fAH346a13"
    }
  ]
}
```