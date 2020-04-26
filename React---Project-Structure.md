The question always is what should be broken out into its own component, and what should be kept grouped at the root level?

In general, components that manage state should be kept pretty minimal in terms of UI impact.

There are two types of files in react: Containers and Components. In general, you want containers to manage the state and not focus on UI. Containers would generally be class based (if not using hooks). Components render to the UI and these would generally be functions and stateless. Keep containers as lean as possible.

The recommended folder structure is to have:

+assets
-components
   -Component1 (folder)
      -Component1.js
      -Component1.css
      +Component1-a (nest as necessary)
   +Component2 (folder)
-containers
   -App.js
   -App.css
   -App.test.js

props which handle functions should be named after the action (clicked, changed, etc.) and not after the function name (i.e. togglePersonsHandler).


 