Query to http://[api-url]/data

It uses GraphQL https://graphql.org/learn/

```
type Data {
  sources: [Source]
  cases: [Case]
}

type Source {
  location: Coordinate
  dates: [DateRange]
  immediate: Boolean
  id: ID
}

type Coordinate {
  longitude: Float
  latitude: Float
}

type DateRange {
  start: Datetime
  end: Datetime
}

type Case {
  postcode: Int
  date: Date
}
```


POST DATA:
```
{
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