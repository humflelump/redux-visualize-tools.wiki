Visualize the dependency graph, identify over-rendering and performance bottlenecks, and debug the entire flow of data from actions to state to selectors to components.

# Installation
`
yarn add redux-visualize-tools
`

# Getting Started
First, add a button that will launch the dev-tools
`
import { windowManager, graph } from "redux-visualize-tools";
windowManager.appendIcon(() => {
  // dev-tool window will relaunch after every update to the app until you close them
  windowManager.autoReloadDevToolsUntilClosed();
});
`


