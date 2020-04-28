# Component Lifecycle Creation
Note: These are called Lifecycle Methods or Lifecycle Hooks (either/or).
Lifecycle Methods are only available in class-based components. They are used to fetch data from the web or to do some cleanup work before a component is removed from the DOM.

# List of Lifcycle Methods
constructor(props)
getDerivedStateFromProps(props,state)
shouldComponentUpdate(nextProps, nextState)
render() 
Update Child Component Props
getSnapshotBeforeUpdate(prevProps,prevState)
componentDidUpdate()

# Description of Lifecycle Methods
constructor(props)
Use to set up state. Do not cause side effects (i.e. server calls)
must call super(props) in here
This is default ES6 class Feature.

getDerivedStateFromProps(props, state)
This is a static method. The static keyword needs to be provided before the method.
Use to sync state. Do not cause side effects.

render()
use to prepare & structure your JSX code.
also renders child props.

componentDidMount()
Use to cause side effects (i.e. server calls). Don't use it to update state as this may cause an infinite loop.


# ComponetLifecycle - Update
Occurs when props or state change
## getDerivedStateFromProps(props,state)
It there to sync local state to the props. You rarely need this

## shouldComponentUpdate(nextProps, nextState)
This hook allows you to cancel the updating process. You would do this for performance considerations. Use carefully as you can break components if you halt the update.

## render()
compiles the code.
Updates the child components. Every child components goes thorugh this lifecycle if their state/props change.

## getSnapshotBeforeUpdate(prevProps, prevState)
Use this to get a snapshot of the dom before making an update. For example get the scrolling position so you can return the user to the same scrolling position on the screen.

## componetDidUpdate
use this to call the server.

### useEffect
On the second argument you have 3 options:
1. pass an empty array to run the code only when the component is destroyed
2. leave blank to have it run on every update cycle
3. specify the data it should watch in the the array, and only update when those data change.

