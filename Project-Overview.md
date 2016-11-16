## Slide/Demo
(Private) https://docs.google.com/presentation/d/1lYrgNPaGtqkBb73HGUwebIqpGWCWGsyd_KypoVadALg/edit

## Project Repos:
- https://github.com/zalando-incubator/pazuzu
- https://github.com/zalando-incubator/pazuzu-registry
- https://github.com/zalando-incubator/pazuzu-ui

## Installation

(Please also refer to README.md)

### Install Docker.
For Mac: https://docs.docker.com/engine/installation/mac/ 
Run “Hello World!” of Docker
https://docs.docker.com/engine/getstarted/step_one/#/step-3-verify-your-installation 
Please run above after you’ve installed docker -or- docker-engine.

### Install GoLang Properly
Please download binary tarball from: https://golang.org/doc/install
Untar downloaded tar-file into your home.
“cd ~ && tar xvfz …”
Then, you get “~/go” directory.
Set “GOROOT” environment variable.
..within your profile script (~/.profile, ~/.bashrc, ~/.zshrc …)
Append line to login script: 
export GOROOT=~/go && export PATH=$PATH:$GOROOT/bin
Log-out & Re-login
Run “go version” in shell, you might get something like…
go version go1.7.3 linux/amd64
Done!

### Build “Pazuzu-CLI” and run test.
Prepare Directory.
mkdir -p ~/go/src/github.com/zalando-incubator/
Checkout Source.
https://github.com/zalando-incubator/pazuzu 
cd ~/go/src/github.com/zalando-incubator/
git clone git@github.com:zalando-incubator/pazuzu.git
Build.
cd ~/go/src/github.com/zalando-incubator/pazuzu/cli/pazuzu
go build
Now you got “pazuzu” executable in .../cli/pazuzu directory. 
Test.
cd ~/go/src/github.com/zalando-incubator/
go test -v ./...