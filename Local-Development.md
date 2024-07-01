# Dev Dependencies for Running Chia

Chia is designed to be incredibly simple to develop. Chia requires only one local dependency in order to run: [Docker](https://www.docker.com/products/docker-desktop/). All other dependencies are encapsulated in the container.

That being said, there a few things that are worth mentioning that will improve DX.

## Helpful Dev Tools

Go has excellent first part tooling when it comes to IDE editing. I'd recommend installing the Go Language Server for your editor of choice.  The Go vscode extension can be found [here](https://marketplace.visualstudio.com/items?itemName=golang.Go). This Go Extension also includes the debug client `Delve`
 
[Prettier](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode) (with the default settings) is the preferred formatter for this project.

## Debugging in Local Development

Chia is developed in vscode. All the necessary launch/debug configs can be found in this repo. The design of the local development docker container may have compatibility issues with other debug clients.

The process that runs the go application in the local development container is Delve, the same process that the vs-code plugin expects to attach to.

Within the container, Air, a file watcher, manages building and executing the go application. When source code files are changed during development, Air automatically rebuilds the project, and delegates the execution of the binary to Delve. When delve executes the binary, unfortunately, any current debug session connected to the execution of a previous version of the binary is closed. This is a known limitation of the vscode-go debug experience, as there is no way to setup automatic reconnection of the debugger.