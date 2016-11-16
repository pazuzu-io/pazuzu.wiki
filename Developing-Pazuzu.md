## Slide/Demo
(Private) https://docs.google.com/presentation/d/1lYrgNPaGtqkBb73HGUwebIqpGWCWGsyd_KypoVadALg/edit

## Project Repos:
- https://github.com/zalando-incubator/pazuzu
- https://github.com/zalando-incubator/pazuzu-registry
- https://github.com/zalando-incubator/pazuzu-ui

## Installation

(Please also refer to README.md)

### Install Docker.
- For Mac: https://docs.docker.com/engine/installation/mac/ 
- Run “Hello World!” of Docker https://docs.docker.com/engine/getstarted/step_one/#/step-3-verify-your-installation 
- Please run above after you’ve installed docker -or- docker-engine.

### Install GoLang /Properly/
- *NOTE* This method/procedure is not absolute truth about /Installing GoLang/.
  - /But/, this would reduces few frictions that you could experience. (If you are new to Go.)
- Please download binary tarball from: https://golang.org/doc/install
- Untar downloaded tar-file into your home.
   ```bash
   cd ~ && tar xvfz ...
   ```
- Then, you get `~/go` directory.
- Set `GOROOT` environment variable within your profile script (Eg. ~/.profile, ~/.bashrc, ~/.zshrc …)
- Append line to login script (e.g. to `~/.profile`): 
   ```bash
   export GOROOT=~/go && export PATH=$PATH:$GOROOT/bin
   ```
- Update your shell
   ```bash
   source ~/.bash_profile
   ```
- Run `go version` in shell, you might get something like
   ```text
   go version go1.7.3 linux/amd64
   ```

### Build “Pazuzu-CLI” and run test.
- Prepare Directory:
   ```bash
   mkdir -p ~/go/src/github.com/zalando-incubator/
   ```

- Checkout Source:
   ```bash
   git clone git@github.com:zalando-incubator/pazuzu.git ~/go/src/github.com/zalando-incubator/pazuzu
   ```
- Build it™:
   ```bash
   cd ~/go/src/github.com/zalando-incubator/pazuzu/cli/pazuzu
   go build
   ```

- Now you got `pazuzu` executable in `.../cli/pazuzu` directory. 
- Run tests:
   ```bash
   cd ~/go/src/github.com/zalando-incubator/
   go test -v ./...
   ```
- Install it™
   ```bash
   go install
   ```