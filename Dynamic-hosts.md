# Dynamic hosts management

How to manage dynamic hosts with Sparrowdo

## Install Sparky

```
git clone https://github.com/melezhik/sparky.git
cd sparky
zef install .

# Initialize Sparky DB
raku db-init.pl6

# Run Sparky daemon
nohup sparkyd &

# Run Sparky Web UI
nohup raku bin/sparky-web.pl6 &
```

## Install Sparrowdo

`zef install https://github.com/melezhik/sparrowdo.git`

## Create sparrowdo scenario

`$ nano sparrowfile`

```raku
package-install "nano";
```

## Setup hosts

`$ nano hosts.raku`
```raku
[
  "localhost", # run on localhost
  "192.168.0.1", # run on remote host using ssh
  "docker:webapp", # run on docker container, named `webapp`
]
```

## Run Sparrowdo
`sparrowdo --host=hosts.raku --bootstrap`

## Check builds in Sparky UI

* Go to 127.0.0.1:3000
* Check queue and recent builds tabs


