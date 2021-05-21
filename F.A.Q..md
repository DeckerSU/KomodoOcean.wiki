# F.A.Q.

**Q1.** Can't understand the structure of repo and it's branches. I tried to build from `master` branch, but seems it have old and only Windows version?

**A.** Yes, you are right. Earlier we have 3 separate branches one per OS, master -> Windows, Linux -> for Linux and MacOS -> MacOS. Since Komodo-Qt (KomodoOcean) have new build subsystem and ability to build static binaries for all 3 OS all of these branches are deprecated. You should use `static` branch to build latest Komodo-Qt. [Static](https://github.com/DeckerSU/KomodoOcean/tree/static) branch is **default** branch for now.

Also repo have `static-experimental` and `static-dev` branches. Normally, path for new changes is following `static-experimental` (bleeding edge of changes) -> `static-dev` (changes that we are currently tested) -> `static` (stable branch), but we don't recommend you to build from experimental or dev branches.

**Q2.** I have a modern Ubuntu 19.04 (Disco Dingo), and during build latest Komodo-Qt (KomodoOcean) i had errors like this:
```
/usr/bin/ld: cannot find -lboost_system
collect2: error: ld returned 1 exit status
```
**A.** After you get this error, inside KomodoOcean folder (repo folder) type following commands:
```
sed -i 's/-lboost_system /-lboost_system-mt /' src/Makefile
make V=1
```
After you will get success on link with boost_system and your `komodo-qt` binary will be placed in `src/qt/komodo-qt` folder. 

**Q3.** After i start komodo-qt i receive the following error "Error: Cannot parse configuration file: Missing komodo.conf. Only use key=value syntax.", what should i do?

**A.** You should create `komodo.conf` configuration file with following content:
```
txindex=1
addnode=5.9.102.210
addnode=78.47.196.146
addnode=178.63.69.164
addnode=88.198.65.74
addnode=5.9.122.241
addnode=144.76.94.38
addnode=89.248.166.91
onlynet=ipv4
rpcuser=komodo
rpcpassword=local321 # don't forget to change password
rpcallowip=127.0.0.1
rpcbind=127.0.0.1
server=1
```
In one of the following locations (depends on your OS):

- Linux - `~/.komodo/komodo.conf`
- Windows - `%APPDATA%\Komodo\komodo.conf`
- MacOS - `~/Library/Application Support/Komodo/komodo.conf`

**Q4.** I have some issues during downloading ZCashParams via `fetch-params` script. Seems it doesn't download `sprout-proving.key` and `sprout-verifying.key` files. Is any solution available?

**A.** Try to change `https://z.cash/downloads` or `https://download.z.cash/downloads` URL in `fetch-params` script on `https://komodoplatform.com/downloads`. You should change all occurrences of mentioned pattern. After, restart script, download should be Ok.  If you are using Windows Komodo Installer, it probably will not obtain ZCashParams also. In that case you should extract `fetch-params` script from a [latest release](https://github.com/DeckerSU/KomodoOcean/releases/latest) archive for your OS, make the modification above and launch `fetch-params` script. 