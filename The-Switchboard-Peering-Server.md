Switchboard does not require any self-hosted peering servers in order to matchmake and connect clients. However, if you wish to host your own, this project comes with a working implementation of a more efficient matchmaking server you can use.


## Running the Server
In order to launch this server, you have a few options. 

### 1. Download the Standalone

This is the preferred option for most users. Each [release](https://github.com/shadowmoose/switchboard.js/releases/latest) comes with prebuild binary files attached in the "Assets" form. Simply download the relevant one for your operating system, and launch it.

### 2. Clone the project, and run it with Yarn

if you wish to run it yourself, or perhaps to make changes, you can simply download the Switchboard source code, run `yarn install`, then launch the server via the `yarn run-server` command. 

### 3. Launch it through Docker

If you want to run via Docker, an image has been created. Check it out over at the [Docker Hub](https://hub.docker.com/r/shadowmoose/switchboard.js). You can also build it yourself by running `yarn build` first, then running `docker build -t switchboard .`

## Configuration
For help with the available config options, run the server with the `--help` flag. Each option supports either a command-line flag, or a `SPS_*` environment variable - both of which can be used to customize how the standalone server operates.

### Most Common Arguments/Environment variables:
+ __--host__  (SPS_HOST) The host address to bind. Default "localhost".

+ __--port__  (SPS_PORT) The port to bind. Default "8080"

+ __--pass__  (SPS_PASS) The passcode to use for this server. Defaults to no password.

+ __--quiet__ (SPS_QUIET) Silence the logging when running standalone. Default "false".

+ __--stats__ (SPS_STAT_FREQ) How frequently, in seconds, to print server stats. Use 0 to disable. Default "60".

+ __--ping_text__ (SPS_PING_TEXT) If true, sends pings using actual WebSocket messages. Default "true".

+ __--ping__  (SPS_PING_FREQ) How frequently, in seconds, to ping connected clients. Default "60".

__Example Launch Command:__ `./peering-server-win.exe --host "localhost" --port "8080" --pass "" --quiet "false" --stats "60" --ping_text "true" --ping "60"`