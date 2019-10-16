# Commands
This page contains information about all commands in plcli.

## Init
`init` creates a file `~/.plcli` that contains four entries that are used by plcli:

Usage: `plcli init`

1. Your PlanetLab username
2. Your PlanetLab password
3. Your default slice to use when connecting (can always be overridden with global flag `--slice`)
4. What SSH key to use

How a `~/.plcli` file might look:
```yml
[auth]
pl_username      = axelni@student.chalmers.se
pl_password      = correcthorsebatterystaple
pl_slice         = chalmersple_2018_10_29
ssh_key_abs_path = ~/.ssh/id_rsa
```
## Connect
`connect` is used to establish a SSH connection to a node attached to your slice.

Usage: `plcli connect NODE`

#### Example: connecting to node `cse-yellow.cse.chalmers.se`
`plcli connect cse-yellow.cse.chalmers.se`

## Execute
`execute` helps you execute commands on one, several or all nodes attached to your default slice. If you wish to execute on multiple hosts, then make sure to supply the hostnames as a comma-separated string. Make sure to enclose the command you wish to execute with quotes.

Usage: `plcli execute COMMAND all|HOST|HOST1,HOST2..`

#### Example: execute command on one node
`plcli execute "ls /" cse-yellow.cse.chalmers.se`
#### Example: execute on multiple nodes
`plcli execute "ls /" cse-yellow.cse.chalmers.se,cse-white.cse.chalmers.se`
#### Example: execute command on all nodes attached to slice
`plcli execute "ls /" all`

## Transfer
`transfer` helps you transfer files/folders to a given node.

Usage: `plcli transfer NODE LOCAL_PATH_TO_FILE_FOLDER TARGET_PATH`

#### Example: transfer folder `foo/` in same directory to `~/bar` on node `cse-yellow.cse.chalmers.se`
`plcli transfer cse-yellow.cse.chalmers.se ./foo \~/bar`

## Slice details
`slice-details` list a bunch of information of your slice.

Usage: `plcli slice-details`

#### Example: list details for default slice
`plcli slice-details`

```
$ plcli slice-details
2019/10/16 13:44:05 Slice details

Creator: 1952
Instantiation: plc-instantiated
SliceAttributeIDS: []
Name: chalmersple_2018_10_29
SliceID: 1578
Created: 1540838211
URL: https://chalmers.se
MaxNodes: 100
PersonIDs: [67982 65557 68247]
Expires: 1573497411
SiteID: 115
PeerSliceID: 0
NodeIDs: [7 22 36 76 91 166 220 288 2603 2607 2644 2667 14784 16111]
PeerID: 0
Description: This slice is currently being used for testing the implementation of a BFT SMR protocol based on Failure Detectors, as part of a M.Sc. thesis during 2019.
```

## List nodes
`list-nodes` lists nodes attached to your default slice (surprise!)

Usage: `plcli list-nodes`

### Example: list nodes attached to default slice
`plcli list-nodes`

```
$ plcli list-nodes
2019/10/16 13:45:48 IDs of nodes attached to slice chalmersple_2018_10_29: [7 22 36 76 91 166 220 288 2603 2607 2644 2667 14784 16111]
```
## Health check

## Discover healthy

## Deploy

## Provision

## Cleanup