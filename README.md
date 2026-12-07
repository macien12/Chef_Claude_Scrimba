# Chef Claude

I built this small React app while following Scrimba's React course. It lets me enter ingredients and see them appear in a list.

## What I learned

- I learned how to split a page into components. `App` brings together `Header` for the title and logo and `Main` for the ingredient form and list.
- I learned how to handle form submissions in React. I used `event.preventDefault()` to keep the page from reloading and `FormData` to read the ingredient from the input.
- I learned how to store a list in `useState` and update it based on its previous value. I used the spread operator to create a new array with the added ingredient.
- I learned how to use `.map()` to turn an array into `<li>` elements and how React uses keys to identify items in a list. Updating the state makes the new ingredient appear on the page.

## Run locally

```bash
npm install
npm start
```
