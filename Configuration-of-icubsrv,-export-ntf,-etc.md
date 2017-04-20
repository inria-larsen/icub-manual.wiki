## Standard configuration with exports on IIT laptop

### Laptop configuration (icubsrv, laptop from IIT)

You can see the shared with showmount:
```
icub@icubsrv:~$ showmount -e icubsrv
Export list for icubsrv:
/exports/local_yarp 10.0.0.0/255.255.255.0
/exports/code       10.0.0.0/255.255.255.0
```

File: /etc/fstab
```
/exports/code 10.0.0.0/255.255.255.0(rw,sync,no_root_squash,no_subtree_check)
/exports/local_yarp 10.0.0.0/255.255.255.0(rw,sync,no_root_squash,no_subtree_check)
```

File: /etc/default/nfs-common
```
# If you do not set values for the NEED_ options, they will be attempted
# autodetected; this should be sufficient for most people. Valid alternatives
# for the NEED_ options are "yes" and "no".

# Do you want to start the statd daemon? It is not needed for NFSv4.
NEED_STATD=

# Options for rpc.statd.
#   Should rpc.statd listen on a specific port? This is especially useful
#   when you have a port-based firewall. To use a fixed port, set this
#   this variable to a statd argument like: "--port 4000 --outgoing-port 4001".
#   For more information, see rpc.statd(8) or http://wiki.debian.org/SecuringNFS
STATDOPTS=

# Do you want to start the gssd daemon? It is required for Kerberos mounts.
NEED_GSSD=
```

File: /etc/default/nfs-kernel-server
```
# Number of servers to start up
RPCNFSDCOUNT=8

# Runtime priority of server (see nice(1))
RPCNFSDPRIORITY=0

# Options for rpc.mountd.
# If you have a port-based firewall, you might want to set up
# a fixed port here using the --port option. For more information,
# see rpc.mountd(8) or http://wiki.debian.org/SecuringNFS
# To disable NFSv4 on the server, specify '--no-nfs-version 4' here
RPCMOUNTDOPTS="--manage-gids"

# Do you want to start the svcgssd daemon? It is only required for Kerberos
# exports. Valid alternatives are "yes" and "no"; the default is "no".
NEED_SVCGSSD=""

# Options for rpc.svcgssd.
RPCSVCGSSDOPTS=""

# Options for rpc.nfsd.
RPCNFSDOPTS=""
```

### PC104 (iCub)

The configuration file for mounting the exports is in ``/etc/rciCub.d/mounts.list``:

```
10.0.0.1....
```




## Installation of exports from icub01

### On icub01

* Install nfs service:
```
sudo apt install nfs-kernel-server
```
This creates the files ``/etc/fstab`` and ``/etc/default/nfs-kernel-server``