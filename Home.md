# Astronomical Data Processing Computer Classroom (R521)

Welcome to the ADP Computer Classroom, operated by NTHU IoA.

## Equipment

There are twenty desktop computers. Their hostnames are **adp00**, **adp01**, **adp02**, ..., **adp19**.

Each computer has

* CPU: AMD Ryzen 5 3400G with Radeon RX Vega 11 Graphics (4 CPUs with 8 threads, and 11 internal GPUs)
* RAM: 32 GB
* Storage: 500 GB SSD (300 GB for `/home`)
* 21.5-inch monitor
* Rechargeable wireless keyboard
* Wireless optical mouse (AA battery)
* Available USB ports: 1 USB 3.1 Gen1 Type-A and 1 USB 3.1 Gen1 Type-C
* Audio ports: 1 headset[+mic] jack (3.5mm TRRS) and 1 microphone input jack (3.5mm TRS)

To distinguish different computers, adhesive labels written with hostnames/numbers are stuck on the bottom left of each monitor (e.g., "**adp00**"), wireless keyboards (e.g., "**00**" for adp00), and mouse devices (e.g., "**00**" for adp00).


## Internet

* All the computers connect to a Wi-Fi network whose SSID is ADP which is provided by the router in R521. *Users should not connect to any other Wi-Fi access points.*

* Each computer has a static IP in the internal wireless local area network (LAN) under ADP and a public account (see the below table and [User Policy](https://github.com/nthu-ioa/R521/wiki#user-policy)). 

* If the user's computer is connected to the same Wi-Fi network (ADP), the user can remotely log in to one of these computers via an SSH connection. For example, to log in to the public account on adp01 from the user's personal computer: `ssh -X astro01@192.168.1.11`.
In addition, if the user is already using one of the computers adp00-adp19, the host IP address in the above SSH command can be replaced by the host's hostname to access one of the other computers on the LAN: `ssh -X astro01@adp01`.

* The computer adp00 is accessible to users from the wide-area network (WAN) in NTHU, of which IPs are 140.114.\*.\* (the connections outside of NTHU are currently restricted). The IP of adp00 in the WAN is 140.114.94.176. If users have connected to the NTHU network, users can first log in to adp00 via SSH and then be able to reach the other computers on the LAN. 

* Fail2ban service is running on adp00. If any connections from the hosts other than 140.114.94.\* (Institute of Astronomy), 192.168.1.\* (LAN) fail to log in five times within 10 min, their IPs will be banned. To unban these IPs, please contact [Sheng-Jun Lin](https://github.com/nthu-ioa/R521/wiki#contact).

| Hostname | Public account | LAN IP       | WAN IP       |
|----------|----------------|--------------|--------------|
| adp00    | astro00        | 192.168.1.10 |140.114.94.176|
| adp01    | astro01        | 192.168.1.11 |
| adp02    | astro02        | 192.168.1.12 |
| adp03    | astro03        | 192.168.1.13 |
| adp04    | astro04        | 192.168.1.14 |
| adp05    | astro05        | 192.168.1.15 |
| adp06    | astro06        | 192.168.1.16 |
| adp07    | astro07        | 192.168.1.17 |
| adp08    | astro08        | 192.168.1.18 |
| adp09    | astro09        | 192.168.1.19 |
| adp10    | astro10        | 192.168.1.20 |
| adp11    | astro11        | 192.168.1.21 |
| adp12    | astro12        | 192.168.1.22 |
| adp13    | astro13        | 192.168.1.23 |
| adp14    | astro14        | 192.168.1.24 |
| adp15    | astro15        | 192.168.1.25 |
| adp16    | astro16        | 192.168.1.26 |
| adp17    | astro17        | 192.168.1.27 |
| adp18    | astro18        | 192.168.1.28 |
| adp19    | astro19        | 192.168.1.29 |

## User Policy

1. Accounts
  * Each computer has one public account. The format is "**astro##**", where "##" is the number in the computer's hostname. For example, computer "**adp00**" has a public account "**astro00**", "**adp01**" has "**astro01**", and so forth. Please contact [Sheng-Jun Lin](https://github.com/nthu-ioa/R521/wiki#contact) for the passwords.
  * A group of accounts can be created for any courses, workshops, or seminars. Please contact [Sheng-Jun Lin](https://github.com/nthu-ioa/R521/wiki#contact).
  <!--
  * Users can request personal accounts as well. Please contact [Sheng-Jun Lin](https://github.com/nthu-ioa/R521/wiki#contact). 
    * *Please tell me what username you prefer. You are free to choose. 3-8 characters are standard. If you have no preference, it is suggested to use your initials followed by your surname.*

    * Every user will have two personal accounts at adp00 and one of the rest computers. The personal account at adp00 is created for the SSH connections from outside of the internal wireless local area network, so please do not permanently store a lot of personal data at adp00. By contrast, the personal account at the other computer is created for storing data, running programs, etc.
-->

2. Hardware
  * If you finish running your program and you are going to leave R521, please (1) turn off the **POWER** of the keyboard and mouse, and (2) move the computer, keyboard, and mouse back to close to the wall.
  * The keyboard charging cables are stored in a box on the desk in the front of R521. If the "battery low" indicator is displayed on the top-right corner of the keyboard, please connect the keyboard with the cable. The other side of the charging cable can be inserted into the USB Type-A port on the computer.
  * If the mouse runs out of power, please replace the AA battery. 

<p align="center"><img src="https://github.com/nthu-ioa/R521/blob/master/keyboard.png" height="180"></p>
<p align="center"><img src="https://github.com/nthu-ioa/R521/blob/master/cables.png" height="180"> <img src="https://github.com/nthu-ioa/R521/blob/master/mouse.png" height="180"></p>

3. Software
  * If you would like to install or upgrade software, please contact [Sheng-Jun Lin](https://github.com/nthu-ioa/R521/wiki#contact).

## Software Environment

The operating system is CentOS 7.

### Software list

* [Analysis Utilities](https://casaguides.nrao.edu/index.php?title=Analysis_Utilities)
  * Installed in two Python (Anaconda) environments, `py3` and `py2`.
* [AstroImageJ](https://www.astro.louisville.edu/software/astroimagej/)
  * Version: 3.2.0
  * Launching command: `astroimagej`
  * Troubleshooting
    - If the default behaviour changes without changing any settings, the reason might be that the previous user changed something. In order to get rid of the unknown changes, please close AstroImageJ and remove the user preference file: `rm ~/.astroimagej/AIJ_Prefs.txt`; then restart AstroImageJ again. A new preference file will be created.
    - Don't save the images in a folder whose path includes Chinese characters. Otherwise, AstroImageJ cannot open the images.
* [Astrometry.net](http://astrometry.net/)
  * Version: 0.80
  * Launching commands: `solve-field`, etc.
* [CASA](https://casa.nrao.edu/casa_obtaining.shtml)
  * Version: 5.6.1-8, 5.5.0-149
  * Users should use the commands, `module load`/`module unload`, to load/unload a specific version of CASA. For example, `module load CASA/5.6.1-8` and `module unload CASA/5.6.1-8`. Please don't load multiple versions at the same time.
  * Launching commands: `casa`, `casaviewer`, etc.
* [CARTA](https://cartavis.github.io/)
  * Version: 1.3
  * Launching command: `carta`
* [Gildas](https://www.iram.fr/IRAMFR/GILDAS/)
  * Version: 2020apr20a
  * Launching commands: `class`, `greg`
* Java
  * Default Java is provided from OpenJDK (commands: `java`, `javaws`)
  * Java Runtime Environment from Oracle is installed under `/usr/java`. Command aliases are defined: `java_oracle`, `javaws_oracle`, which is useful for launching ALMA OT and JCMT OT.
* [Montage](http://montage.ipac.caltech.edu/docs/download2.html)
  * Version: 6.0
  * Installed for the Python package, aplpy.
* Python
  * Anaconda3-2020.02
  * Two Python environments have been created, `py3` (Python 3.7) and `py2` (Python 2.7).
  * Default environment is `py3`. Users can see the prefix in the terminal prompt: `(py3) [astro00@adp00 ~]$`
  * Switch to `py2`: `conda activate py2`. Switch back to `py3`: `conda activate py3`.
  * For the installed packages, please check `conda list`.
* [RADMC-3D](https://www.ita.uni-heidelberg.de/~dullemond/software/radmc-3d/)
  * Version: 0.41, 2.0 (currently 2.0 is only installed on adp00 and adp01)
  * Launching command: `radmc3d`
  * Users should use the `module` commands to load/unload a specific version. The Python front-end, radmc3dPy, will be loaded as well.
* [Scisoft8](http://www.eso.org/sci/software/scisoft/Scisoft-contents.html) 
  * A group of data analysis tools. For example, ds9, Karma, Miriad, TOPCAT, etc.
  * ds9 Troubleshooting
    - Don't save the images in a folder whose path includes Chinese characters. Otherwise, ds9 cannot open the images.
* [SExtractor](https://www.astromatic.net/software/sextractor)
  * Launching command: `sex`
* [Starlink](http://starlink.eao.hawaii.edu/starlink/rsyncStarlink)
  * Users should use `module load` to load Starlink; i.e., `module load Starlink`. However, users can only open a new terminal to unload Starlink from the environment. It is because Starlink is activated by a setup script, that makes `module unload` invalid. 
  * Please note that Starlink conflicts with CASA. Don't load both CASA and Starlink at the same time.

## Contact

Sheng-Jun Lin sjlin@gapp.nthu.edu.tw