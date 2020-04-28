Three Steps:
0. Design the app in a conceptual sense (wireframing etc.)
1. Component Tree/Component Structure
2. Application State (what do you need to keep track of)
3. Components vs. Containers - which are stateless, which are stateful? Using hooks, or classes?

# Layout and Component Tree

# Application State
Managing the state on the app level is usually not the idea place because a lot of infrastructure like app settings don't need access to the state. Look to put it in the highest level of the app that is the main function.
