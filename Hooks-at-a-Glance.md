[Hooks at a Glance](https://reactjs.org/docs/hooks-overview.html)

Excerpt

**But what is a Hook?**
Hooks are functions that let you “hook into” React state and lifecycle features from function components. Hooks don’t work inside classes — they let you use React without classes. (We don’t recommend rewriting your existing components overnight but you can start using Hooks in the new ones if you’d like.)

React provides a few built-in Hooks like useState. You can also create your own Hooks to reuse stateful behavior between different components. We’ll look at the built-in Hooks first. See link above for more information.

**Effect Hook**
You’ve likely performed data fetching, subscriptions, or manually changing the DOM from React components before. We call these operations “side effects” (or “effects” for short) because they can affect other components and can’t be done during rendering.

The Effect Hook, useEffect, adds the ability to perform side effects from a function component. It serves the same purpose as componentDidMount, componentDidUpdate, and componentWillUnmount in React classes, but unified into a single API. See link above for more information.

Additional Resources:
[Making Sense of React Hooks](https://medium.com/@dan_abramov/making-sense-of-react-hooks-fdbde8803889)
[useHooks](https://usehooks.com/)
[Awesome React Hooks](https://github.com/rehooks/awesome-react-hooks)
[Hooks API Reference](https://reactjs.org/docs/hooks-reference.html)
[Using the Effect Hook](https://reactjs.org/docs/hooks-effect.html)