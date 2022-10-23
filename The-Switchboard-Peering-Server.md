Switchboard does not require any self-hosted peering servers in order to matchmake and connect clients. However, if you wish to host your own, this project comes with a working implementation of a more efficient matchmaking server you can use.


## Running the Server
In order to launch this server, you have two options. 

### 1. Download the Standalone

This is the preferred option for most users. Each [release](https://github.com/shadowmoose/switchboard.js/releases/latest) comes with prebuild binary files attached in the "Assets" form. Simply download the relevant one for your operating system, and launch it.

### 2. Clone the project, and run it with Yarn

if you wish to run it yourself, or perhaps to make changes, you can simply download the Switchboard source code, run `yarn install`, then launch the server via the `yarn run-server` command. 

## Configuration
For help with the available config options, run the server with the `--help` flag. Each option supports either a command-line flag, or a `SPS_*` environment variable - both of which can be used to customize how the standalone server operates.