# Installation with `git`

```bash
git clone https://github.com/FluffySnowman/fastmap.git
cd fastmap
bash RUN.sh
```

# Installation through `wget`

Go to the [releases page](https://github.com/FluffySnowman/fastmap/releases) and download the latest version using the Download button or by running the following command:

For this example I will use the first release link. Replace the version number and alpha/beta with the release you choose download

```bash
wget git clone https://codeload.github.com/FluffySnowman/fastmap/zip/refs/tags/fastmap-v0.9.7.aplha
unzip fastmap-fastmap-v0.9.7.aplha.zip
cd fastmap-fastmap-v0.9.7.aplha
bash RUN.sh
```

# Installation with `curl`

```bash
curl -o fastmap.zip "https://codeload.github.com/FluffySnowman/fastmap/zip/refs/tags/fastmap-v0.9.7.aplha"
unzip fastmap.zip
cd fastmap-fastmap-v0.9.7.aplha
bash RUN.sh
```


<br>
<hr>
<br>

# Other components' installations for full functionality

TO RUN THE `GP` (GRPAHICAL PINGING MODULE) YOU WILL HAVE TO INSTALL `gping` MANUALLY.

Either go to the site of gping and install it by following the steps [gping site](https://github.com/orf/gping)

Or for debian follow these instructions:-

```bash
chmod +x gping_install.sh

#for debian gping

./gping_install.sh
```

You can also use the snap store to install `gping`.`gping` is a module in the fastmap program which can be used to generate graphs of latency to multiple hosts at the same time

<br>

To use the stresstest (ddos testing tool), you will have to install it through python3-pip

On Debian the installation is as follows

```bash
cd fastmap
cd stress_testing

pip3 install -r req.txt

#OR

python3 -m pip install -r req.txt
```

<br>

To use the `rustscan` module you will have to [install RustScan](https://github.com/RustScan/RustScan).

<br>

A python pip3 installation is required for the `pymap` module.

```
python3 -m pip install -r req.txt
```

You must have these libraries installed.

```
figlet curl jq lolcat nmap sudo tcpdump traceroute host mtr tmux aircrack-ng vnstat vnstati randtype speedtest-cli bash zenmap figlet wavemon snort zenity libnotify-bin libpcap-dev bison flex snort zmap
```

Install these with your prefered package manager for your linux distribution (apt, pacman, yum, dnf etc.).

Example- for debian distributions, the installation would look like this:

```
xargs sudo apt-get install -y < requirements.txt
```

OR you could install it using the program `install.sh`. To run the install: `bash install.sh` OR `chmod +x install.sh && ./install.sh`.

To update, use the file `update.sh` by running the command `bash update.sh`

<hr>

# BINMAP INSTALLATION IS BROKEN. DO NOT USE

If you wish to install this program globally then you will have to change the mode and move it to your binaries folder (`/usr/bin`). To do this follow these steps-

```bash
git clone https://github.com/FluffySnowman/fastmap.git && cd fastmap/binmap && bash install.sh && chmod +x fastmap.sh && sudo cp * /usr/bin/
```

If you get an error related to the `docs` folder do not be alarmed. The `docs` folder has no important files related to the runtime of the program. Just images for the `README.md` file.

If you wish to install this program in the folder and keep it in `/usr/bin` too then you can run `bin_install.sh`.

```bash
bash bin_install.sh
```