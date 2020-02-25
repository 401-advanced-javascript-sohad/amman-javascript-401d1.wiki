## How do you write a react component?

1. Divide components into stateful “containers” and stateless “presenters”.
2. Pass functions (“callbacks”) that change the container state as props to children.
3. If two components need access to the same state, move the state into their common parent

## What is high order component in react JS?

A higher-order component (HOC) is an advanced technique in React for reusing component logic. ... They are a pattern that emerges from React's compositional nature. Concretely, a higher-order component is a function that takes a component and returns a new component.


## What are high order components?

Higher order components are JavaScript functions used for adding additional functionalities to the existing component. These functions are pure, which means they are receiving data and returning values according to that data. If the data changes, higher order functions are re-run with different data input.



## Can I pass a component as a prop?

As said, there is no way passing props from a child to a parent component. But you can always pass functions from parent to child components, whereas the child components make use of these functions and the functions may change the state in a parent component above.

## What is props in react?
“Props” is a special keyword in React, which stands for properties and is being used for passing data from one component to another. But the important part here is that data with props are being passed in a uni-directional flow. ( one way from parent to child)


## Can you extend a react component?
Extending a Component allows us to pass props to a user defined class when a constructor is not present like it is in the App class. We can also define functions like setState in Component which will then be inherited into any class that extends the Component





1- First, install create-react-app and make a new project with it.
Installation
You can install React Router from the public npm registry with either npm or yarn. Since we’re building a web app, we’ll use react-router-dom in this guide.

Example: Basic Routing
In this example we have 3 “pages” handled by the router: a home page, an about page, and a users page. As you click around on the different <Link>s, the router renders the matching <Route>.Note: Behind the scenes a <Link> renders an <a> with a real href, so people using the keyboard for navigation or screen readers will still be able to use this app.import React


`> from "react";`
`> import {`
`>   BrowserRouter as Router,`
`>   Switch,`
`>   Route,`
`>   Link`
`> } from "react-router-dom";`

`> export default function App() {`
`>   return (`
`>     <Router>`
`>       <div>`
`>         <nav>`
`>           <ul>`
`>             <li>`
`>               <Link to="/">Home</Link>`
`>             </li>`
`>             <li>`
`>               <Link to="/about">About</Link>`
`>             </li>`
`>             <li>`
`>               <Link to="/users">Users</Link>`
`>             </li>`
`>           </ul>`
`>         </nav>`

`>         {/* A <Switch> looks through its children <Route>s and`
`>             renders the first one that matches the current URL. */}`
`>         <Switch>`
`>           <Route path="/about">`
`>             <About />`
`>           </Route>`
`>           <Route path="/users">`
`>             <Users />`
`>           </Route>`
`>           <Route path="/">`
`>             <Home />`
`>           </Route>`
`>         </Switch>`
`>       </div>`
`>     </Router>`
`>   );`
`> }`

`> function Home() {`
`>   return <h2>Home</h2>;`
`> }`

`> function About() {`
`>   return <h2>About</h2>;`
`> }`

`> function Users() {`
`>   return <h2>Users</h2>;`
`> }`





2nd Example: Nested Routing
This example shows how nested routing works. The route /topics loads the Topics component, which renders any further <Route>'s conditionally on the paths :id value.import React from "react";
`import {`
  `BrowserRouter as Router,`
  `Switch,`
  `Route,`
  `Link,`
  `useRouteMatch,`
  `useParams`
`} from "react-router-dom";`

`export default function App() {`
  `return (`
    `<Router>`
      `<div>`
        `<ul>`
          `<li>`
            `<Link to="/">Home</Link>`
          `</li>`
          `<li>`
            `<Link to="/about">About</Link>`
          `</li>`
          `<li>`
            `<Link to="/topics">Topics</Link>`
          `</li>`
        `</ul>`

        `<Switch>`
          `<Route path="/about">`
            `<About />`
          `</Route>`
          `<Route path="/topics">`
            `<Topics />`
          `</Route>`
          `<Route path="/">`
            `<Home />`
          `</Route>`
        `</Switch>`
      `</div>`
    `</Router>`
  `);`
`}`

`function Home() {`
  `return <h2>Home</h2>;`
`}`

`function About() {`
  `return <h2>About</h2>;`
`}`

`function Topics() {`
  `let match = useRouteMatch();`

  `return (`
    `<div>`
      `<h2>Topics</h2>`

      `<ul>`
        `<li>`
          `<Link to={`${match.url}/components`}>Components</Link>`
        `</li>`
        `<li>`
          `<Link to={`${match.url}/props-v-state`}>`
            `Props v. State`
          `</Link>`
        `</li>`
      `</ul>`

      `{/* The Topics page has its own <Switch> with more routes`
          `that build on the /topics URL path. You can think of the`
          `2nd <Route> here as an "index" page for all topics, or`
          `the page that is shown when no topic is selected */}`
      `<Switch>`
        `<Route path={`${match.path}/:topicId`}>`
          `<Topic />`
        `</Route>`
        `<Route path={match.path}>`
          `<h3>Please select a topic.</h3>`
        `</Route>`
      `</Switch>`
    `</div>`
  `);`
`}`

`function Topic() {`
  `let { topicId } = useParams();`
  `return <h3>Requested topic ID: {topicId}</h3>;`
`}`
