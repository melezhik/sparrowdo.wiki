# Dynamic hosts management

How to provision dynamic hosts with Sparrowdo and Sparky

# Hosts supported

* `docker` 

Docker instances on the same machine. Using `docker exec`.

* `localhost` 

The same machine.

* `remote hosts` 

Ssh protocol.

# OS supported

Most of Linuxes, see [bootstrap.sh](https://github.com/melezhik/sparrowdo/blob/master/resources/bootstrap.sh)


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

```bash
# # we will need Bleeding edge versions of Sparrow6 and Sparrowdo
zef install https://github.com/melezhik/sparrow6.git 
zef install https://github.com/melezhik/sparrowdo.git
```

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

Hosts specification. Hosts file should be a Raku code returning an Array of hosts, where host is a one of the following:

* `localhost` - localhost, run Sparrowdo as is, no remote execution
* `hostname` - remotehost, run Sparrowdo on remote host `hostname` using ssh protocol
* `docker:name` - docker, run Sparrowdo on docker container, named `name` using `docker exec`

## Run Sparrowdo
`sparrowdo --host=hosts.raku --bootstrap`

## Check builds in Sparky UI

* Go to 127.0.0.1:3000

* Check queue and recent builds tabs

![sparky deployments](https://raw.githubusercontent.com/melezhik/images/master/sparky-hosts.png)

# Advanced topics

## Tags

Tags are symbolic labels attached to hosts, allow to separate one host from another.

To assign tag one need to declare hosts in `host` file using Raku Hash notation:

```raku
[
   %( host => "192.168.0.1", tags => "loadbalancer" ),
   %( host => "192.168.0.2", tags => "frontend" ),
   %( host => "192.168.0.3", tags => "database" ),
]
```

To handle tag, use `tags()` function within sparrowdo scenario:

```raku
if tags()<loadbalancer> or tags()<frontend> {
  package-install "nginx";
} elsif tags()<database> {
  package-install "mysql";
}
```

One can attach more then one tag using `,` separator:

```raku
 %( tag => "database,dev" );
```

One can filter out certain hosts by providing `--tags` cli option:

```raku
sparrowdo --sparrowfile=database.raku --tags=database,prod --host=hosts.raku
```

## Terraform integration

As Terrafrom keeps hosts configuration in `state` JSON file, it's very easy to parse it and feed hosts into sparrowdo:

`hosts.raku:`

```raku
use JSON::Tiny;

my $data = from-json("/home/melezhik/projects/terraform/examples/aws/terraform.tfstate".IO.slurp);

my @aws-instances = $data<resources><>.grep({ .<type> eq "aws_instance" }).map({.<instances>.flat}).flat;

my @list;

for @aws-instances -> $i {
  push @list, %( 
    host => $i<attributes><public_dns>, 
    tags => 'aws' 
  );
} 

@list
```  