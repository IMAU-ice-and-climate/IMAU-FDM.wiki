# Intro to the ECMWF

## Set up 

Reference link: https://www.ecmwf.int/en/computing/access-computing-facilities/how-log

To set up ssh:

1. install teleport <=13 from [website](https://goteleport.com/download/) (do not use brew! installs version > 13)
2. `teleport-login` (might need to add `--force-clean`)
3. `mkdir ~/.ssh` and `touch ~/.ssh/config`if don't already exist
4. `open ~/.ssh/config` and edit ssh config file, replacing ecmwfusername with your username and user.address@somewhere.com with your email
```
Match host jump.ecmwf.int exec "tsh status --proxy %h >/dev/null 2>&1 || tsh --proxy %h login"
Host jump.ecmwf.int a?-* a??-* hpc-* hpc2020-* ecs-*
  User ecmwfusername
  IdentityFile ~/.tsh/keys/jump.ecmwf.int/user.address@somewhere.com
  CertificateFile ~/.tsh/keys/jump.ecmwf.int/user.address@somewhere.com-ssh/jump.ecmwf.int-cert.pub
  HostKeyAlgorithms +ssh-rsa*,rsa-sha2-512
  PubkeyAcceptedKeyTypes +ssh-rsa*
  ServerAliveInterval 60
  TCPKeepAlive yes
 
Host a?-* a??-* hpc-* hpc2020-* ecs-*
  ProxyJump jump.ecmwf.int
```
5. run `ssh hpc-login`
6. once you're logged in, run `ssh-key-setup`

## Copying to/from tape
- add `e` in front of common bash commands, e.g., `els`,`epwd`,`emkir`
-  `ecd ../USER` to switch to that tape, then use `els` to list files but note that it won’t appear in path
- to copy from tape, `ecp ec:PATH/TO/FILE PATH/TO/LOCAL/DIR`
	- to copy directories to local, can do in parallel if you can specify general types
		- e.g., `ecp ec:./tskin* & ecp ec:./ff10m . & ...`
- to copy to tape, `ecp PATH/TO/FILE ec:PATH/TO/LOCAL/DIR`

## Software

1. Load software package that's already installed: `module load SOFTWWARE/VERSION.NUMBER`

2. For software you always want loaded, add it to `bash_profile`:
```
cd $HOME
`touch ~/.bash_profile` #make bash_profile file
`vim ~/.bash_profile` #open in vim

#add e.g.,
if [[ "$ECPLATFORM== "hpc2020" ]]; then
	module load SOFTWARE1
	module load SOFTWARE2
	...
fi
```

3. to load popular python packages, run `module load python3`

4. if you need to use other version of packages in python, create an environment

```bash
module load python3
mkdir -p $PERM/venvs
cd $PERM/venvs
python3 -m venv --system-site-packages ENV_NAME
source $PERM/venvs/ENV_NAME/bin/activate
pip install PACKAGE VERSION
```

## Storage spaces

`$HOME` for code etc
`$PERM` (big) data used frequently
`$HPCPERM` big (data) files used for parallel computing
`$SCRATCH` daily work; unused files deleted after 30 days -> files need to be `touch`ed to stick around
`$TEMPDIR` or `$SCRATCHDIR` for temporary files
`quota`: get storage info

## Useful tools
### Using rmate to tunnel

You can use rmate to tunnel to my local computer to make code editing easier.

[rsub instructions](https://github.com/henrikpersson/rsub?tab=readme-ov-file)
[rmate instructions](https://github.com/textmate/rmate)

1. install sublime
2. install `rsub` using sublime package manager
3. restart sublime
4. open `.ssh/config`and add `RemoteForward 52698 127.0.0.1:52698` under`Host jump.ecmwf.int a?-* a??-* hpc-* hpc2020-* ecs-*` 
5. ssh into ECMWF
6. run 
```bash
curl -Lo ~/bin/rmate https://raw.githubusercontent.com/textmate/rmate/master/bin/rmate
chmod a+x ~/bin/rmate
```
7. add `export PATH="$PATH:$HOME/bin"` to `bash_profile`
8. now you can type `rmate FILENAME` and edit the file in sublime on your system

### Using rsync to transfer files

You can use [rsync](https://github.com/rsyncproject/rsync) to transfer files to/from the HPC. 

on first transfer: `rsync -avz --partial FILE_TO_TRANSFER hpc-login:DESTINATION-FILE-PATH`
on subsequent transfer: `rsync -avz --append FILE_TO_TRANSFER hpc-login:DESTINATION-FILE-PATH`
