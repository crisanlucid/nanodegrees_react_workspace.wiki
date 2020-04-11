
## What resources can you recommend to build a diagram with React?

* Data Flow Diagram [[video]](https://www.youtube.com/watch?v=hO8u07-WTOk)

* Example Flow Data Diagram with React [[picture]](https://medium.com/@kenlynterai/data-handling-in-reactjs-c53f66b45309)

* Tools: [[google draw]](https://docs.google.com/drawings)

## Which benefit applies to Controlled Components that doesn't apply to "uncontrolled" components?
Controlled Components allow you to update your UI based on the form itself


## Can be the code bellow put into Stateless Functional Component?
```
    <form onSubmit={this.addItem}>
      <input
        type="text"
        placeholder="Enter New Item"
        value={this.state.value}
        onChange={this.handleChange}
      />
      <button disabled={this.inputIsEmpty()}>Add</button>
    </form>
``` 

Cannot be a Stateless Functional
Component because forms in React are Controlled Components, meaning React
manages the data that's rendered on the screen when someone types something into
the form and what to do with that data.


### this.state should not be used to calculate the next state
```
// CORRECT: Use the updater function form to access prevState

this.setState((prevState, props) => ({
  orders: prevState.orders + props.increment
}));
```

### In case of developing a new feature how do you proceed in React?
Remember that React favours composing components together. So we want to create our new piece of UI as a standalone component and use composition to include it in another component.


### Every time when you are typing into the search bar, the cursor disappears, and in React world, that will be a sign of unexpected component re-rendering

 render props instead of component props to avoid the unnecessary component render
* https://reacttraining.com/react-router/web/api/Route/render-func
* https://reacttraining.com/react-router/web/api/Route/component