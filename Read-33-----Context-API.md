_**# Context API**_


_**When to Use Context Context is designed to share data that can be considered “global” for a tree of React components, such as the current authenticated user, theme, or preferred language. For example, in the code below we manually thread through a “theme” prop in order to style the Button component:**_

_**class App extends React.Component { render() { return ; } }**_

_**function Toolbar(props) { // The Toolbar component must take an extra "theme" prop // and pass it to the ThemedButton. This can become painful // if every single button in the app needs to know the theme // because it would have to be passed through all components. return (**_

_**); }**_
_**class ThemedButton extends React.Component { render() { return ; } } Using context, we can avoid passing props through intermediate elements:**_

_**// Context lets us pass a value deep into the component tree // without explicitly threading it through every component. // Create a context for the current theme (with "light" as the default). const ThemeContext = React.createContext('light');**_

_**class App extends React.Component { render() { // Use a Provider to pass the current theme to the tree below. // Any component can read it, no matter how deep it is. // In this example, we're passing "dark" as the current value. return ( <ThemeContext.Provider value="dark"> </ThemeContext.Provider> ); } }**_

_**// A component in the middle doesn't have to // pass the theme down explicitly anymore. function Toolbar(props) { return (**_

_**); }**_
_**class ThemedButton extends React.Component { // Assign a contextType to read the current theme context. // React will find the closest theme Provider above and use its value. // In this example, the current theme is "dark". static contextType = ThemeContext; render() { return ; } } Before You Use Context Context is primarily used when some data needs to be accessible by many components at different nesting levels. Apply it sparingly because it makes component reuse more difficult.**_

_**If you only want to avoid passing some props through many levels, component composition is often a simpler solution than context.**_

_**For example, consider a Page component that passes a user and avatarSize prop several levels down so that deeply nested Link and Avatar components can read it:**_

_**// ... which renders ... // ... which renders ... // ... which renders ... It might feel redundant to pass down the user and avatarSize props through many levels if in the end only the Avatar component really needs it. It’s also annoying that whenever the Avatar component needs more props from the top, you have to add them at all the intermediate levels too.**_
_**One way to solve this issue without context is to pass down the Avatar component itself so that the intermediate components don’t need to know about the user or avatarSize props:**_

_**function Page(props) { const user = props.user; const userLink = ( ); return ; }**_

_**// Now, we have: // ... which renders ... // ... which renders ... // ... which renders ... {props.userLink} With this change, only the top-most Page component needs to know about the Link and Avatar components’ use of user and avatarSize.**_

_**This inversion of control can make your code cleaner in many cases by reducing the amount of props you need to pass through your application and giving more control to the root components. However, this isn’t the right choice in every case: moving more complexity higher in the tree makes those higher-level components more complicated and forces the lower-level components to be more flexible than you may want.**_

_**You’re not limited to a single child for a component. You may pass multiple children, or even have multiple separate “slots” for children, as documented here:**_

_**function Page(props) { const user = props.user; const content = ; const topBar = ( ); return ( ); } This pattern is sufficient for many cases when you need to decouple a child from its immediate parents. You can take it even further with render props if the child needs to communicate with the parent before rendering.**_

_**However, sometimes the same data needs to be accessible by many components in the tree, and at different nesting levels. Context lets you “broadcast” such data, and changes to it, to all components below. Common examples where using context might be simpler than the alternatives include managing the current locale, theme, or a data cache.**_

_**API React.createContext const MyContext = React.createContext(defaultValue); Creates a Context object. When React renders a component that subscribes to this Context object it will read the current context value from the closest matching Provider above it in the tree.**_

_**The defaultValue argument is only used when a component does not have a matching Provider above it in the tree. This can be helpful for testing components in isolation without wrapping them. Note: passing undefined as a Provider value does not cause consuming components to use defaultValue.**_

_**Context.Provider <MyContext.Provider value={/* some value */}> Every Context object comes with a Provider React component that allows consuming components to subscribe to context changes.**_

_**Accepts a value prop to be passed to consuming components that are descendants of this Provider. One Provider can be connected to many consumers. Providers can be nested to override values deeper within the tree.**_

_**All consumers that are descendants of a Provider will re-render whenever the Provider’s value prop changes. The propagation from Provider to its descendant consumers is not subject to the shouldComponentUpdate method, so the consumer is updated even when an ancestor component bails out of the update.**_

_**Changes are determined by comparing the new and old values using the same algorithm as Object.is.**_

_**Note**_

_**The way changes are determined can cause some issues when passing objects as value: see Caveats.**_

_**Class.contextType class MyClass extends React.Component { componentDidMount() { let value = this.context; /* perform a side-effect at mount using the value of MyContext / } componentDidUpdate() { let value = this.context; / ... / } componentWillUnmount() { let value = this.context; / ... / } render() { let value = this.context; / render something based on the value of MyContext */ } } MyClass.contextType = MyContext; The contextType property on a class can be assigned a Context object created by React.createContext(). This lets you consume the nearest current value of that Context type using this.context. You can reference this in any of the lifecycle methods including the render function.**_

_**Note:**_

_**You can only subscribe to a single context using this API. If you need to read more than one see Consuming Multiple Contexts.**_

_**If you are using the experimental public class fields syntax, you can use a static class field to initialize your contextType.**_

_**class MyClass extends React.Component { static contextType = MyContext; render() { let value = this.context; /* render something based on the value / } } Context.Consumer <MyContext.Consumer> {value => / render something based on the context value */} </MyContext.Consumer> A React component that subscribes to context changes. This lets you subscribe to a context within a function component.**_

_**Requires a function as a child. The function receives the current context value and returns a React node. The value argument passed to the function will be equal to the value prop of the closest Provider for this context above in the tree. If there is no Provider for this context above, the value argument will be equal to the defaultValue that was passed to createContext().**_

_**Note**_

_**For more information about the ‘function as a child’ pattern, see render props.**_

_**Context.displayName Context object accepts a displayName string property. React DevTools uses this string to determine what to display for the context.**_

_**For example, the following component will appear as MyDisplayName in the DevTools:**_

_**const MyContext = React.createContext(/* some value */); MyContext.displayName = 'MyDisplayName';**_

_**<MyContext.Provider> // "MyDisplayName.Provider" in DevTools <MyContext.Consumer> // "MyDisplayName.Consumer" in DevTools Examples Dynamic Context A more complex example with dynamic values for the theme:**_

_**theme-context.js**_

_**export const themes = { light: { foreground: '#000000', background: '#eeeeee', }, dark: { foreground: '#ffffff', background: '#222222', }, };**_

_**export const ThemeContext = React.createContext( themes.dark // default value ); themed-button.js**_

_**import {ThemeContext} from './theme-context';**_

_**class ThemedButton extends React.Component { render() { let props = this.props; let theme = this.context; return ( <button {...props} style={{backgroundColor: theme.background}} /> ); } } ThemedButton.contextType = ThemeContext;**_

_**export default ThemedButton; app.js**_

_**import {ThemeContext, themes} from './theme-context'; import ThemedButton from './themed-button';**_

_**// An intermediate component that uses the ThemedButton function Toolbar(props) { return ( Change Theme ); }**_

_**class App extends React.Component { constructor(props) { super(props); this.state = { theme: themes.light, };**_

_**this.toggleTheme = () => {**_
  _**this.setState(state => ({**_
    _**theme:**_
      _**state.theme === themes.dark**_
        _**? themes.light**_
        _**: themes.dark,**_
  _**}));**_
_**};**_
_**}**_

_**render() { // The ThemedButton button inside the ThemeProvider // uses the theme from state while the one outside uses // the default dark theme return ( <ThemeContext.Provider value={this.state.theme}> </ThemeContext.Provider> ); } }**_

_**ReactDOM.render(, document.root); Updating Context from a Nested Component It is often necessary to update the context from a component that is nested somewhere deeply in the component tree. In this case you can pass a function down through the context to allow consumers to update the context:**_

_**theme-context.js**_

_**// Make sure the shape of the default value passed to // createContext matches the shape that the consumers expect! export const ThemeContext = React.createContext({ theme: themes.dark, toggleTheme: () => {}, }); theme-toggler-button.js**_

_**import {ThemeContext} from './theme-context';**_

_**function ThemeTogglerButton() { // The Theme Toggler Button receives not only the theme // but also a toggleTheme function from the context return ( <ThemeContext.Consumer> {({theme, toggleTheme}) => ( <button onClick={toggleTheme} style={{backgroundColor: theme.background}}> Toggle Theme )} </ThemeContext.Consumer> ); }**_

_**export default ThemeTogglerButton; app.js**_

_**import {ThemeContext, themes} from './theme-context'; import ThemeTogglerButton from './theme-toggler-button';**_

_**class App extends React.Component { constructor(props) { super(props);**_

_**this.toggleTheme = () => {**_
  _**this.setState(state => ({**_
    _**theme:**_
      _**state.theme === themes.dark**_
        _**? themes.light**_
        _**: themes.dark,**_
  _**}));**_
_**};**_

_**// State also contains the updater function so it will**_
_**// be passed down into the context provider**_
_**this.state = {**_
  _**theme: themes.light,**_
  _**toggleTheme: this.toggleTheme,**_
_**};**_
_**}**_

_**render() { // The entire state is passed to the provider return ( <ThemeContext.Provider value={this.state}> </ThemeContext.Provider> ); } }**_

_**function Content() { return (**_

_**); }**_
_**ReactDOM.render(, document.root); Consuming Multiple Contexts To keep context re-rendering fast, React needs to make each context consumer a separate node in the tree.**_

_**// Theme context, default to light theme const ThemeContext = React.createContext('light');**_

_**// Signed-in user context const UserContext = React.createContext({ name: 'Guest', });**_

_**class App extends React.Component { render() { const {signedInUser, theme} = this.props;**_

_**// App component that provides initial context values**_
_**return (**_
  _**<ThemeContext.Provider value={theme}>**_
    _**<UserContext.Provider value={signedInUser}>**_
      _**<Layout />**_
    _**</UserContext.Provider>**_
  _**</ThemeContext.Provider>**_
_**);**_
_**} }**_

_**function Layout() { return (**_

_**); }**_
_**// A component may consume multiple contexts function Content() { return ( <ThemeContext.Consumer> {theme => ( <UserContext.Consumer> {user => ( )} </UserContext.Consumer> )} </ThemeContext.Consumer> ); } If two or more context values are often used together, you might want to consider creating your own render prop component that provides both.**_

_**Caveats Because context uses reference identity to determine when to re-render, there are some gotchas that could trigger unintentional renders in consumers when a provider’s parent re-renders. For example, the code below will re-render all consumers every time the Provider re-renders because a new object is always created for value:**_

_**class App extends React.Component { render() { return ( <Provider value={{something: 'something'}}> ); } } To get around this, lift the value into the parent’s state:**_

_**class App extends React.Component { constructor(props) { super(props); this.state = { value: {something: 'something'}, }; }**_

_**render() { return ( ); } }**_