## Requirements
* Python 3.6 or higher with `pip` and `virtualenv`

## Production setup
0. Create a directory (`mkdir maubot`) and enter it (`cd maubot`).
1. Set up a virtual environment.
   1. Create with `virtualenv -p /usr/bin/python3 .`
   2. Activate with `source ./bin/activate`
2. Install with `pip install --upgrade maubot`
3. Copy `example-config.yaml` to `config.yaml` and update to your liking.
4. Create the log directory and all directories used in `plugin_directories` (usually `mkdir plugins trash logs`)
5. Start with `python -m maubot`.
6. The management interface should now be available at `http://localhost:29316/_matrix/maubot` or whatever you configured.

### Upgrading
1. Run the install command again (install step #2).
2. Restart maubot.

## Development setup
0. Clone the repository.
1. _Optional, but strongly recommended:_ Set up a virtual environment.
   1. Create with `virtualenv -p /usr/bin/python3 .venv`
   2. Activate with `source .venv/bin/activate`
2. Install dependencies with `pip install -r requirements.txt`
3. Build the frontend
   0. Install [Node.js](https://nodejs.org/en/) and yarn (`npm install --global yarn`)
   1. `cd maubot/management/frontend`
   2. Install dependencies with `yarn`
   3. Build with `yarn build`
4. Continue from step 3 of the production setup

### Upgrading
1. Pull changes from Git.
2. Update dependencies with `pip install --upgrade -r requirements.txt`.
3. Restart maubot.