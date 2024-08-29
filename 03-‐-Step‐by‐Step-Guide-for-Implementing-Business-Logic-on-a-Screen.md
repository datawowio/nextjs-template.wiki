The solution is to use a Redux-like approach:

- **Design the State Shape**: This object state will be the single source of truth for your screen.
- **List All Actions on the Screen:**
  - User actions
  - System actions
- **Create Reducers:** Define reducers to update the state for each action.
- **Use useImmerReducer:** Set up the state and reducer with useImmerReducer.
- **Bind State to the UI:** Connect the state to your UI components.
- **Handle Actions and Events:** Use the dispatch function to update the state with the appropriate payload for every action or event handler.