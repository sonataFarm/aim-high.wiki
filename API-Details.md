## API Routes:

```js
GET    api/users/current   // fetch current user's info (includes followed users)
POST   api/users           // create new user

POST   api/session         // log in
DELETE api/session         // log out

GET    api/goals           // fetch current user's goal
POST   api/goals
GET    api/goals/:id       
PATCH  api/goals/:id       
DELETE api/goals/:id       

GET    api/super-goals     // fetch current user's superGoals
POST   api/super-goals     
GET    api/super-goals/:id
PATCH  api/super-goals/:id
DELETE api/super-goals/:id

POST   api/reviews         
GET    api/reviews/:id     
PATCH  api/reviews/:id     
DELETE api/reviews/:id     
```

## Route Details

## ```/users```

### ```GET /users/current```
Fetch current user
```js
GET /users/1

=> {
    "user": {
        id: 1,
        username: "sonataFarm"
        email: "nathaniel.festinger@gmail.com"
    }
}
```

### ```POST /users/current```
Create new user
```js
POST /users(
    data: {
      user: {
        username: "sonataFarm",
        email: "nathaniel.festinger@gmail.com",
        password: "123456"
      }

success => {
    "user": {
        id: 1,
        username: "sonataFarm",
        email: "nathaniel.festinger@gmail.com"
    }
}

err => { errors }
```

## ```/session```

### ```POST /session```
Create new session
```js
POST /session(
  data: {
    user: {
      username: "sonataFarm",
      password: 123456
    }
  }
)

success => {
  "user": {
    id: 1,
    username: "sonataFarm",
    email: "nathaniel.festinger@gmail.com",
  }
}

err => { errors }
```

### ```DELETE /session```
Delete a session
```js
DELETE /session

success => respond with 204 (https://stackoverflow.com/questions/17093572/what-should-i-render-when-destroying-a-record/17093684)

err => { errors }
```
## ```/goals```

### ```GET /goals```
Fetch current user's goals
```js
GET /goals

=> { "goals": [
  {
    "id": 1,
    "description": "A goal",
    "motivation": "Because I want to"
  }, ...
] }
```

### ```POST /goals```
Create a new goal
```js
POST /goals

=> {
  "goal": {
    "id": 1,
    "user_id": 1,
    "super_goal_id": 1,
    "description": "A goal",
    "motivation": "I want it",
    "impact": "It will make my life better",
    "strategy": "I will do it every day",
    "deadline": "10-21-2021",
    "evidence": "I did x y and z",
    "satisfaction": "I feel happy"
  },
  "obstacles": [
    {
      "id": 1,
      "goal_id": 1,
      "description": "An obstacle",  
      "solution": "Overcome it"
    }, ...
  ],
  "reviews": [
    {
      "id": 1,
      "goal_id": 1,
      "date": "01/21/2021",
      "entry": "I reviewed this goal today."
    }
  ]
}
```
## Goals model
```js
GET /goals/1

=> {
  goal: {
    "id": 1,
    "user_id": 1,
    "super_goal_id": 1,
    "description": "A goal",
    "motivation": "I want it",
    "impact": "It will make my life better",
    "strategy": "I will do it every day",
    "deadline": "10-21-2021",
    "evidence": "I did x y and z",
    "satisfaction": "I feel happy"
  },
  "obstacles": [
    {
      "id": 1,
      "goal_id": 1,
      "description": "An obstacle",  
      "solution": "Overcome it"
    }, ...
  ],
  "reviews": [
    {
      "id": 1,
      "goal_id": 1,
      "date": "01/21/2021",
      "entry": "I reviewed this goal today."
    }, ...
  ],
}
```

## SuperGoals model
```js
GET /super-goals/1

=> {
 {
    "id": 1,
    "description": "A goal",
    "motivation": "I want it",
    "impact": "It will make my life better"
  }
}
```