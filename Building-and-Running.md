> Note: Thea is a heavy WIP, and so these pre-requisites are temporary and will change as we continue develop.
For example, the installation of Node.JS is planned to be a dev-only dependency as we can [[use our Docker integration|Docker-Integration]] to launch a container to serve the UI.

## Prerequisites

First, lets get some prerequisites out of the way.

#### Go language tools
To enable local building of Thea, install the [Go language](https://go.dev/doc/install) on your system. Ensure that you've correctly configured your Go tools, including that the `GOPATH` is in your system `PATH` (as per the install instructions).

#### Docker Engine
Thea uses Docker to create [[fully managed services|Docker-Integration]], mainly a Postgres instance which serves as the main persistent data store for Thea.

**Note:** If you plan to [[provide your own Postgres database|Configuration#Providing-Your-Own-Postgres]] (not recommended), then you do **not** need to install Docker Engine. Otherwise, follow the instructions [here to install Docker Engine](https://docs.docker.com/engine/install/).

#### NodeJS
In order to use the Svelte web UI, you'll need to manually build/run it using `npm`, so you'll need to install [grab Node.JS](https://nodejs.org/en/download).

## Configuration
Before you continue to building and running Thea, it's important that you've read and followed the instructions in [[Configuration|Configuration]]! Without doing so, Thea will fail to launch due to missing mandatory configuration.

## Building and Running Thea
You'll be happy to hear that building Thea is super simple, so you're done with the hard part. Simply:
1. Clone the git repository in to `$GOPATH/src` (e.g. `$HOME/go/src/Thea`)
1. CD in to the repository and run `go install`. This builds Thea, and places the executable in the location specified by the `GOBIN` environment variable (which will be `$GOPATH/bin` by default).
1. You're now ready to launch Thea, and assuming you've correctly configured your system `PATH`, a `Thea` executable should be available. 
1. Run Thea!

Unless you have explicitly disabled all of the [[Docker services|Docker-Integration]], then Thea will take a moment to start up for the first time.

> You can follow [[these instructions|Configuration##setting-a-custom-logging-level]] to customize logging.

To **stop** Thea, simply use `CTRL+C` to start a coordinated shutdown. Ensure Thea has fully started up before using this though, as Thea doesn't listen for the `CTRL+C` signal until startup has completed (meaning premature usage will kill Thea, and leave it in an unclean state).

> If you're struggling with `go install` (e.g. the `Thea` executable cannot be found), you can fallback to using `go build` or `go run` instead.

## Serving the Web UI
This one is really simple!

1. Ensure `npm` is correctly installed
1. CD in to the `website/` directory of your Thea clone
1. Run `npm install` to grab all the dependencies you need
1. Finally, run `npm run dev` to start the server

This will launch a web server on `0.0.0.0:5000`. The HOST and PORT can be overriden using the `WS_HOST` and `WS_POST` environment variables.

## Next Steps...
- Learn about how Thea [[processes your items|Thea-Pipeline]]
- Provide some [[dummy testing data|Testing-Thea]]
- Discover how Thea [[communicates problems to it's users|Trouble-Management]]
- Explore [[all the ways you can configure Thea|Configuration#reference-yaml-file]]