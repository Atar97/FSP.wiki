# Sample State

```javascript
  {
    entities: {
      users: {
        1: {
          id: 1,
          email: austin@email.com,
          fname: Austin,
          lname: Cotant,
          DOB: '1/1/1998',
          gender: M
        }
        2: {
          id: 2,
          email: steve@email.com,
          fname: Steve,
          lname: Guy,
          DOB: '2/3/1991',
          gender: 'M'
        }
      },

      routes: {
        3: {
          id: 3,
          creator_id: 1,
          location: 'Madison',
          map: 234,
          distance: 2301
        },
      },

      workouts: {
        1: {
          id: 1,
          user_id: 1,
          start_time: 16:30,
          duration: 234,
          route_id: 3
      },

      friends: {
        1: {
          id: 1,
          friend1_id: 1,
          friend2_id: 2
        }
      },
      
      comments: {
        1: {
          id: 1,
          user_id: 1,
          commentable_type: 'route',
          commentable_id: 3,
          body: 'Nice route!'
        }
      }
    }
  }
```
