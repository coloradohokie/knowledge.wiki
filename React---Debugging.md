There are four tools that help with handling and managing errors in React.

# Error Messages
Read the error in the console log. the top line is your biggest clue. Also look for a line number which can be helpful.

# Logical Errors
Logical errors don't always have error messages. When this happen use Chrome developer tools > Sources tab. This shows your code structure under localhost. Use the source maps to add breakpoints.

# React Developer Tools
This is a chrome plug-in. It includes a Components tab which enables you to see which components are being rendered and what props they have. This appears as a tab in the Chrome Dev Tools.

# Using Error Boundaries
This enables the system to fail gracefully. Create an ErrorBoundary component. Make it a class component. Include state and set it to {hasError: false, errorMessage: ''}. Use componentDidCatch

componentDidCatch = (error, info) => {
this.setStat({hasError: true, errorMessage: error});

import the error message to the component that might throw the error.
Wrap the component that might fail in the <ErrorBoundary> tag.

Only use error boundaries when you are dealing with code that may fail and is outside your control. Don't use it to hide bad code.

Note that this only really shows in production mode; it does not show in dev mode; you will still get the error screen.


