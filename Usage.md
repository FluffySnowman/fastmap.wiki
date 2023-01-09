This command line application is very versatile and can run `x` amount of times depending on your requirements.
The first variable you will have to enter to start the program will be "i". This is the value of a number below 100 to which the program will loop and the value of "i" will increment till it reaches 100 after which the program will terminate.

This is what it should look like:

<p align="center">
<img src="https://user-images.githubusercontent.com/51316255/205437707-54ab5dc2-e674-4381-876e-e2d69879377a.png" />
</p>

This will cause the program to loop from 80-100 (20 times). This value can be changed according to your needs but DO NOT go above 100.
Every time you return a commnand, the value of "i" will increment hence causing the application to terminate after the limit is reached.

# All Commands and Usage

<details><summary><h2>Basic Commands</h2></summary>
<details><summary><h3>help</h3></summary>

This command displays help list.

Example:

<p align="center">
<img src="https://user-images.githubusercontent.com/51316255/172866907-f3e26d06-8cf6-4ae9-a8f5-6c6eb8c47451.png" />
</p>
<a href="#all-commands-and-usage">Back to Top</a>
</details>
<details><summary><h3>banner</h3></summary>

Prints the banner (fastmap) in a random figlet font.
<a href="#all-commands-and-usage">Back to Top</a>
</details>
<details><summary><h3>ping</h3></summary>

Pings specified host for specified amount of time (seconds).

To use this module, follow the exmaple given below:

<p align="center">
<img src="https://raw.githubusercontent.com/FluffySnowman/fastmap/master/docs/ping_example.png" />
</p>
<a href="#all-commands-and-usage">Back to Top</a>
</details>
<details><summary><h3>gp</h3></summary>

Pings specified host(s) in graphical ascii graph format.

<p align="center">
<img arc="https://raw.githubusercontent.com/FluffySnowman/fastmap/master/docs/gping_0x1.png" />
<img src="https://raw.githubusercontent.com/FluffySnowman/fastmap/master/docs/gping_0x2.png" />
</p>
<a href="#all-commands-and-usage">Back to Top</a>
</details>
<details><summary><h3>ss</h3></summary>

Shows all running ss process on LO and Network

<p align="center">
<img src="https://user-images.githubusercontent.com/51316255/173027999-df21c55f-1828-4a12-b386-0766c8db6433.png" />
</p>
<a href="#all-commands-and-usage">Back to Top</a>
</details>
<details><summary><h3>tpackets</h3></summary>

Opens tcp packet capturing module

To use this module, you will need to input the interface name that you want to capture packets on. After which the process will start. When you think you have captured enough packets, press cntl+c and they will be printed into the console. Alternatively you could pres
s cntl+c and ignore the text in the console and open wireshark and read the packets manually from the `packets.pcap` file.
<a href="#all-commands-and-usage">Back to Top</a>
</details>
<details><summary><h3>trace</h3></summary>

Traces the route of packets to a specified host (default 30 hops).
<a href="#all-commands-and-usage">Back to Top</a>
</details>
<details><summary><h3>nsl</h3></summary>

Lookups nameservers of specified host.
<p align="center">
<img src="https://raw.githubusercontent.com/FluffySnowman/fastmap/master/docs/nsl.png" />
</p>
<a href="#all-commands-and-usage">Back to Top</a>
</details>
<details><summary><h3>gtrace</h3></summary>

Traces the route of packets to a specified host on a GUI (Graphcial User Interface).
<a href="#all-commands-and-usage">Back to Top</a>
</details>
<details><summary><h3>lhost</h3></summary>

Looks up host just like the nsl command but better :)

<p align="center">
<img src="https://raw.githubusercontent.com/FluffySnowman/fastmap/master/docs/lhost.png" />
</p>
<a href="#all-commands-and-usage">Back to Top</a>
</details>
<details><summary><h3>pymap</h3></summary>

Performs ARP scan on the specified network. This module uses python3 and the prerequisites will have to be install manually.
<a href="#all-commands-and-usage">Back to Top</a>
</details>
<details><summary><h3>pyport</h3></summary>

Performs a port scan for the specified host. This module requires python3 and the prerequisites will have to be install manually.

<p align="center">
<img src="https://raw.githubusercontent.com/FluffySnowman/fastmap/master/docs/pyport.png" />
</p>
<a href="#all-commands-and-usage">Back to Top</a>
</details>
<details><summary><h3>traffic</h3></summary>

Calculates traffic for the specified network interface. You will require vnstat and vnstati to run in the background and the program will collect that data and display it in a graph in the folder of fastmap. It should look like this:

<p align="center">
<img src="https://raw.githubusercontent.com/FluffySnowman/fastmap/master/docs/vnstatcmd.png" />
</p>

<p align="center">
<img src="https://raw.githubusercontent.com/FluffySnowman/fastmap/master/docs/vnstati_pi.png" />
</p>
<a href="#all-commands-and-usage">Back to Top</a>
</details>
<details><summary><h3>speed</h3></summary>

Runs speedtest-cli to test latency, upload speed and download speed to the nearest server.
Simply type in speed to the `>>>` prompt in the program and the rest will be done automatically.
<a href="#all-commands-and-usage">Back to Top</a>
</details>
<details><summary><h3>snort</h3></summary>

NOTE: You must have snort installed and configured already before running this command or you will run into errors

Runs snort with configured constants set by the user when installing and performs it on the network (Given by the prompt of `gateway/netmask`) and sniffs for malicious traffic and intrusions on the network.

<p align="center">
<img src="https://user-images.githubusercontent.com/51316255/186068061-a4b1ef41-af24-4ec4-8d53-18993200e266.png" />
</p>

Type in the gateway/netmask and the rest will be done automatically.
<a href="#all-commands-and-usage">Back to Top</a>
</details>
<details><summary><h3>zenmap</h3></summary>
Opens `zenmap`.
<a href="#all-commands-and-usage">Back to Top</a>
</details>
</details>

<a href="#all-commands-and-usage">Back to Top</a>

<details><summary><h2>Advanced Commands<h2></summary>

<details><summary><h3>netmap<h3></summary>

Opens netmap modue (extension of nmap tool)

Follow the steps: enter the IP you wish to scan and press enter. Then you will get an option to select the type of scan you wish to perform.
There are multiple types of scans you can perform ranging from ARP scans to port scans.

Example:
<p align="center">
<img src="https://raw.githubusercontent.com/FluffySnowman/fastmap/master/docs/lpscan.png" />
</p>

The `lp` scan lists all the open ports with a count so that you don't need to go through all the salad of text that nmap throws into the terminal.
Of course there is an option to do a normal port scan with triple verbosity as shown in the screenshot `port`. Simple type in the scan you wish to perform and the program will do the rest.

<a href="#all-commands-and-usage">Back to Top</a>
</details>

<details><summary><h3>zmap<h3></summary>

`zmap` is an insanely fast network/port scanner that can scan mostly everything.

The usage is simple: Enter the IP in CIDR notation which you wish to scan, the port in the second prompt and then press enter and the results will be saved to respective files.


PROBLEMS:-
- `ZMAP` due to sending too many requests too fast can lead to IP blacklisting/banning and can hence lead to you losing access to important parts of the internet. This can happen if you scan the whole of the internet or any large range which has sites that have scan t
rackers.
- `ZMAP` by default, blocks running network scans on local networks. To change this: navigate to `/etc/zmap/` and edit the file `/etc/zmap/blacklist.conf` by adding `#` before the ranges you wish to scan so it gets unblocked and will run smoothly. Example:

<p align="center">
<img src="https://user-images.githubusercontent.com/51316255/205429310-c4b51a40-ba66-49d0-af07-e656886d4372.png" />
</p>

Here's an example of how the `zmap` module works:

<p align="center">
<img src="https://user-images.githubusercontent.com/51316255/205429427-5edba681-1c78-4faf-8c3d-b539383f666b.png" />
</p>

<a href="#all-commands-and-usage">Back to Top</a>
</details>












<details><summary><h3>fapi<h3></summary>

To use this module you must configure your Fing API on your computer or any device on the network. Enter the Fing API url with key after the `?` as shown on the Fing app's local API page. Simple enter the Fing API url and follow the steps.

Next you will have an option to display all the raw `.json` data. ONLY enter `y` or `n` as the program does not have data verification in place at the moment.
If you do not wish to display the raw data enter `n` to the console and press enter. This will give you an option to parse the json data with jq.

jq is a command line json data parser. You can find the syntax manual/documentation for it [here](https://stedolan.github.io/jq/manual/)

<a href="#all-commands-and-usage">Back to Top</a>
</details>

</details>
<a href="#all-commands-and-usage">Back to Top</a>⏎