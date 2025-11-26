# @dimensionalpocket/dps-dev

This package facilitates running the DPS apps in a local development environment.

## Project Structure

This is a Bun project with workspaces. Each workspace folder refers to an DPS app. Those apps can be either Bun or Rust. The workspace organization allows the `bun dev` command to run across all workspaces in the monorepo.

For Rust apps, the `bun dev` command inside its workspace will use `cargo` to run the app.

## Requirements

For this to work, this project's folder needs to be in the same folder as the other DPS packages, like so:

```
..
├── dps-dev          <-- this package
├── dps-auth-api     <-- API in Rust
├── dps-auth-web     <-- Web app in Bun/Vue
(etc)
```

This is because the `dps-dev` package uses local file references to the other packages in its `package.json` workspaces configuration.

The folders for each DPS package must match their Github repository names.

Additionally, you must have `mise` installed. This will ensure that when `cd`ing into each package folder, the correct tools will be used.

## Usage

There are no dependencies to install. Once the requirements above are met, simply run:

```bash
bun dev
```

This will start all the DPS apps in development mode.
