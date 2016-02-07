Components Wrapping Components

Let's take a look at how components can wrap other components. This is a neat way for us to apply special rules to other components. This is how you can also create shared components(like modals or tooltips) that need to have their own markup which you want to pass in as elements rather data. 

ie. 
```
<Tooltip>
  <div>
    <h1>Special Tip!</h1>
  <div>        
</Tooltip>
```
vs.
```
<Tooltip
  hOneText={"Special Tip here!"}
/>
```

Rather than having to pass in attributes to a Tooltip component, we can just pass in JSX elements rather than having to update/alter the existing `Tooltip` when we need it to change or having to duplicate it.

Look at the elements in the React developer tools. 

