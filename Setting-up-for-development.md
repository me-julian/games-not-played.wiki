This project uses [VS Code development containers](https://code.visualstudio.com/docs/devcontainers/containers).

## Prerequisites

-   [Visual Studio Code](https://code.visualstudio.com/)
-   [VS Code Dev Containers Extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers).
-   [Docker with Docker Compose](https://www.docker.com/)

Linux users should install [Docker Engine, Docker CLI & Docker Compose](https://docs.docker.com/engine/install/).

Windows and macOS users will need [Docker Desktop](https://www.docker.com/products/docker-desktop/).
Windows users should also ensure [WSL2](https://docs.docker.com/desktop/windows/wsl/) is enabled.

More info on ensuring your Docker installation is compatible with VS Code dev containers can be found [here](https://code.visualstudio.com/docs/devcontainers/containers#_getting-started).

## Configuring the development environment

1. Ensure you've installed the above prerequisites and your form of Docker is running.

2. Start VS Code.

3. Clone the repository
    - Use `CTRL+SHIFT+P` and select the task `Dev Containers: Clone Repository in Named Container Volume`. The repository will cloned into a Linux volume for the dev container to use which should be faster for Windows and macOS users.

Upon connecting to your dev container, it will start up a development MySQL database in Docker for you.

4. Use `CTRL+SHIFT+P` and select `First Time Setup` to create and migrate the database.

5. Setup development .env variables
    - Copy the .env.empty file to .env, then add your RAWG API token to the RAWG_API_TOKEN variable (not publicly available, request it or make your own).

5. Use `CTRL+SHIFT+P` and select `Dev` to start the client and api. You're now ready to start developing.

6. Connect to the app on your host machine at _localhost:5173_.