# Manual Setup (Not Recommended)

The dev container setup is recommended and automated, but if you prefer to set up the environment manually or the dev container didn't work, follow the instructions below to manually set up the environment.

## Install System-Level Dependencies

- Install bun (<https://bun.com/get>)
- Install vault (<https://developer.hashicorp.com/vault/install>)
- Install jq (<https://jqlang.org/download/>)
- Install ruff (<https://docs.astral.sh/ruff/installation/>)
- Install Python 3 (<https://www.python.org/downloads/>)

## Install Bun Dependencies

1. Run `bun install`

2. Set up environment variables by running the following commands in the root directory:
   1. `bun run vault:setup`
   2. `bun run vault:pull all local`

## Run the Applications

1. Follow the instructions in the [server README](apps/server/README.md) to start the server.

2. Keeps the server running and open another terminal. Follow the instructions in [apps/data/README.md](apps/data/README.md) to populate the database.

3. To populate the database, run the following command in `apps/data`:

   ```zsh
   python3 floorplans/deserializer/database_population.py
   ```

4. You can kill the server after the database is populated, so the port is available in the next step.

5. Follow the instructions in [apps/web/README.md](apps/web/README.md) or [apps/visualizer/README.md](apps/visualizer/README.md) to start developing on the web or visualizer!