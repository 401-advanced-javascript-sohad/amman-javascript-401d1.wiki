**Actions**
When calling a asynchronous API, there are two crucial moments in time: the moment you start the call, and the moment when you receive an answer (or a timeout).

Each of these moment require a change in application state
this requires you to dispatch normal actions to be processed by reducers synchronously
**Three API Request Actions**
* Action informing the reducer a request has been started
Example: this triggers an isFetching flag in state and UI shows a spinner
* Action informing reducers request has finished
reducer may then merge new data into the state it manages and reset isFetching
UI hides spinner and displays the new data
* Action informing reducer that fetch has failed
reducer may reset isFetching and UI may display an error message

**Redux Thunk Middleware**
* helps when you need to use synchronous action creators with network requests
* Thunk allows an action creator to return a function instead of an object, the action creator becomes a "thunk"
* the returned function gets executed by Redux Thunk middleware
* function doesn't have to be pure and can have side effects (such as executing asynchronous API calls)
* function can also dispatch actions