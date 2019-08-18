Visualize the dependency graph, identify over-rendering and performance bottlenecks, and debug the entire flow of data from actions to state to selectors to components.

# Installation
```
yarn add redux-visualize-tools
```

# Getting Started
First, add a button that will launch the dev-tools. Launching can also be done programmatically.
```javascript
import { windowManager } from "redux-visualize-tools";

// Create a button that launches the tools in bottom-left of the screen
windowManager.appendIcon(() => {
  // dev-tool window will relaunch after every update to the app until you close the window
  windowManager.autoReloadDevToolsUntilClosed();
});
```

Second, enhance the redux store. This unlocks functionality like debugging actions and time travel debugging.
```
import { graph } from 'redux-visualize-tools';
import reducer from './reducer';
import { createStore } from 'redux';

export const store = graph.enhance(createStore)(reducer);
```


