## Redux
Carefully go over the  [Update Patterns and Designing](https://redux.js.org/recipes/structuringreducers/immutableupdatepatterns) the [State Shape pages](https://redux.js.org/basics/reducers#designing-the-state-shape) in the Redux documentation.

Remember, that doing a shallow copy of the top level is not sufficient - [nestedState objects](https://redux.js.org/recipes/structuring-reducers/immutable-update-patterns#common-mistake-2-only-making-a-shallow-copy-of-one-level) should be copied as well


[React/Redux sample projects](https://github.com/reduxjs/redux/tree/master/examples) to solidify your understanding of the material and learn different architectures for building React/Redux apps. Here's an approach to try:

1. Go through each example and see how:
     * the components work together;
     * what information is stored in the store;
     * how the data in the store is modified;
     * how the project is structured.
1. Determine the similarities and the differences between the architecture of the different examples.
1. Practice your new skills.

Further Research: tutorial and resource links I've collected on React, Redux, ES6
[Compilation of React & Redux Links by Mark Erikson](https://github.com/markerikson/react-redux-links)