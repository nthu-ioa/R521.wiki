# Astronomical Data Processing Computer Classroom (R521)

Welcome to the ADP Computer Classroom, operated by NTHU IoA.

## Latest News

* adp18's and adp14's keyboards are defective products. adp18's has no response while adp14's produces multiple responses from one key. They needed to be mailed back to the company irocks in Taipei for repairing.
* adp08's network setting has not be configured correctly.

## Equipment

There are twenty desktop computers. Their hostname are **adp00**, **adp01**, **adp02**, ..., **adp19**.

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

* All the computers connect to a Wi-Fi network whose SSID is ADP provided by the router at R521. *Users cannot connect any other Wi-Fi access points.*

* Each computer has a static IP in the internal wireless local area network (WLAN) under ADP and a public account (see [User Policy](https://github.com/nthu-ioa/R521/wiki#user-policy)). Users can remotely log in to one of these computers with a SSH connection if users also connect to the Wi-Fi network, ADP.

| Hostname | IP           | Public account |
|----------|--------------|----------------|
| adp00    | 192.168.1.10 | astro00        |
| adp01    | 192.168.1.11 | astro01        |
| adp02    | 192.168.1.12 | astro02        |
| adp03    | 192.168.1.13 | astro03        |
| adp04    | 192.168.1.14 | astro04        |
| adp05    | 192.168.1.15 | astro05        |
| adp06    | 192.168.1.16 | astro06        |
| adp07    | 192.168.1.17 | astro07        |
| adp08    | 192.168.1.18 | astro08        |
| adp09    | 192.168.1.19 | astro09        |
| adp10    | 192.168.1.20 | astro10        |
| adp11    | 192.168.1.21 | astro11        |
| adp12    | 192.168.1.22 | astro12        |
| adp13    | 192.168.1.23 | astro13        |
| adp14    | 192.168.1.24 | astro14        |
| adp15    | 192.168.1.25 | astro15        |
| adp16    | 192.168.1.26 | astro16        |
| adp17    | 192.168.1.27 | astro17        |
| adp18    | 192.168.1.28 | astro18        |
| adp19    | 192.168.1.29 | astro19        |

* The computer adp00 is accessible to users from the wide area network (WAN) in NTHU, of which IPs are 140.114.\*.\* (the connections outside of NTHU are currently restricted). The IP of adp00 in the WAN is 140.114.94.176. If users have connected to the NTHU network, users can firstly log in to adp00 and then become able to reach the other computers in the WLAN. 

* Fail2ban service is running on adp00. If any connections from the hosts other than 140.114.94.\*, 192.168.1.\* fail to log in five times within 10 min, their IPs will be banned. To unban these IPs, please contact Sheng-Jun Lin.

## User Policy

1. Accounts
  * Each computer has one public account. The format is "**astro##**", where "##" is the number in the computers' hostnames. For example, computer "**adp00**" has a public account "**astro00**", "**adp01**" has "**astro01**", and so forth. Please contact Sheng-Jun Lin for the passwords.
  * A group of accounts can be created for any courses, workshops, or seminars. Please contact Sheng-Jun Lin.
  <!--
  * Users can request personal accounts as well. Please contact Sheng-Jun Lin. 
    * *Please tell me what username you prefer. You are free to choose. 3-8 characters is standard. If you have no preference, it is suggested to use your initials followed by your surname.*

    * Every user will have two personal accounts at adp00 and one of the rest computers. The personal account at adp00 is created for the SSH connections from outside of the internal wireless local area network, so please do not permanently store a lot of personal data at adp00. By contrast, the personal account at the other computer is created for storing data, running programs, etc.
-->

2. Hardware
  * If you finish running your program and you are going to leave R521, please (1) turn off the **POWER** of the keyboard and mouse, and (2) move the computer, keyboard, and mouse back to close to the wall.
  * The keyboard charging cables are stored in a box on the desk in the front of R521. If the "battery low" indicator displayed on the top-right corner of the keyboard, please connect the keyboard with the cable. The other side of the charging cable can be inserted into the USB Type-A port on the computer.
<img src="https://github.com/nthu-ioa/R521/blob/master/keyboard.png" height="180">

  * If the mouse runs out of power, please replace the AA battery.
<img src="https://github.com/nthu-ioa/R521/blob/master/mouse.png" height="200">

3. Software
  * If you would like to install or upgrade software, please contact Sheng-Jun Lin.

## Software Environment

The operating system is CentOS 7.

### Software list

* [Analysis Utilities](https://casaguides.nrao.edu/index.php?title=Analysis_Utilities)
  * Installed in two Python (Anaconda) environments, `py3` and `py2`.
* [AstroImageJ](https://www.astro.louisville.edu/software/astroimagej/)
  * Version: 3.2.0
  * Launching command: `astroimagej`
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
  * Switch to `py2`: `source activate py2`. Switch back to `py3`: `source activate py3`.
  * For the installed packages, please check `conda list`.
* [RADMC-3D](http://www.ita.uni-heidelberg.de/~dullemond/software/radmc-3d/description.html)
  * Version: 0.41
  * Launching command: `radmc3d`
  * The Python front-end, radmc3dPy, has been installed to two Python (Anaconda) environments, `py3` and `py2`.
* [Scisoft8](http://www.eso.org/sci/software/scisoft/Scisoft-contents.html) 
  * A group of data analysis tools. For example, ds9, Karma, Miriad, TOPCAT, etc.
* [SExtractor](https://www.astromatic.net/software/sextractor)
  * Launching command: `sex`
* [Starlink](http://starlink.eao.hawaii.edu/starlink/rsyncStarlink)
  * Users should use `module load` to load Starlink; i.e., `module load Starlink`. However, users can only open a new terminal to unload Starlink from the environment. It is because Starlink is activated by a setup script, that makes `module unload` invalid. 
  * Please note that Starlink conflicts with CASA. Don't load both CASA and Starlink at the same time.

## Contact

Sheng-Jun Lin sjlin@gapp.nthu.edu.tw