## Basic Installation

1) Clone the tools repo: `git clone https://github.com/monolith-network/tools.git`
2) Go into the `deploy` directory `cd tools/deploy`
3) Run `sudo python3 deploy.py --full`

This will install all required libraries and build/ install all monolith related tools.

If you don't want to install this as a root user, the pieces can be installed manually :

```
bosley:deploy/ (main) $ ./deploy.py                                                                                                                                                                                        
usage: deploy.py [-h] [--required] [--scripts] [--libs] [--apps] [--full]

options:
  -h, --help  show this help message and exit
  --required  Install required libs
  --scripts   Install build scripts
  --libs      Install build project libs
  --apps      Install build project apps
  --full      Do a full install
```

## Post Installation 

In the home folder of the user that installed monolith there should now exist a `~/.monolith` directory with some configurations. If there is not, perhaps it is in the root user's home (if installed with sudo)

The `monolith` application has been installed to `/usr/local/bin/monolith` so it should be callable from anywhere as typically `/usr/local/bin` is int he `$PATH` environment variable. 


## Running 

Monolith takes a single argument, either `info` (to get system hardware information), or a configuration file as detailed [here](https://github.com/monolith-network/docs/blob/main/monolith.md).
