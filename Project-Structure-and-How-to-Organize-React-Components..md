## Project Structure

WIP

## Organize React Components

- **Page:** Similar to a controller in the MVC pattern on the back end.
  - Renders the screens on a page.
- **Screens:** Container components that are stateful.
  - Renders the components both server-side and client-side.
- **Components:** Presentational components that are stateless.
  - Just a dumb view component.
  - Follows the design system.
  - Renders content from data passed via props.
  - Usually has no internal state, except for form control components that need to manage their own state.
  - Includes a Storybook file in each component folder.
