# Component Swapping vs. Traditional Server Requests

## How SPA Architecture Replaces Traditional MPA Models

In the traditional MPA approach, adding an item requires a request to the server, which generates a new HTML page and causes a full page reload. This disrupts user experience with flickering and lost context. In contrast, the Vue SPA uses **component state management** (with `ref()` and `reactive()`) to update the UI locally. When you add an item, Vue's reactivity system immediately updates the DOM without a server round-trip, and the `transition-group` component smoothly animates the change. The entire application state lives in JavaScript memory, so all interactions—adding, removing, displaying items—happen instantly in the browser, making the app feel native and responsive. Component swapping replaces HTTP requests entirely; instead of navigating to new pages, the same Vue component reactively updates its internal state and re-renders only the affected DOM elements.

## Implementation Details
- **Reactivity**: Used `ref()` for the input field and `reactive()` for the inventory object
- **Lifecycle**: `onMounted()` hook simulates an API fetch of initial inventory data
- **State Mutation**: The `.value` property is used to mutate the `newItem` ref
- **Dynamic Updates**: Adding/removing items updates the list instantly without page refresh
