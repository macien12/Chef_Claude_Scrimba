# Chef Claude

I built Chef Claude while learning React on Scrimba. I can add ingredients to a list and use the “Get a recipe” button to show or hide a sample Beef Bolognese recipe.

## What I learnt

- I used `useState` to keep track of the ingredients and whether the recipe is visible.
- I handled form submissions with a React form action and used `FormData.get()` to read the ingredient from the input.
- I used the previous state to add an ingredient to a new array with the spread operator and to toggle the recipe’s visibility.
- I used `.map()` to turn the ingredients into JSX list items and gave each item a React key.
- I used conditional rendering to show the recipe prompt once there are at least four ingredients and to display the recipe when its visibility state is true.
- I split the UI into components, kept the state in `Main`, and passed the ingredient list and click handler to `IngredientsList` through props.

## Run locally

```bash
npm install
npm start
```
