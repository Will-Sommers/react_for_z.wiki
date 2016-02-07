The main point of this file is to look at three things.

1. Look at `getInitialState`, this is a place where we set up component local state for our components and is a member of one of the React lifecycle methods.

2. Look at how the `flipColor` function is passed down to child components. This component is executed in the context of the parent no matter where it is called. React has one-way data flow. 

3. Look at the `console.logs`. What happens when component #3 flips? What happens when the color is flipped. 
