# Only Recipes

The `only-recipes` MCP server connects to the user's Only Recipes account
(recipe box, grocery list and meal planner).

- Searching the public library, opening a recipe and importing a recipe from a
  link work without signing in.
- Saving, editing, collections, the grocery list and the meal plan need the
  user to sign in. If a tool reports that sign-in is required, run
  `/mcp auth only-recipes` and ask the user to complete the browser sign-in.
- Recipes saved this way are private to the user's kitchen.
