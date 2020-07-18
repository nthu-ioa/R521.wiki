# Astronomical Data Processing Computer Classroom (R521)

Welcome to the ADP Computer Classroom, operated by NTHU IoA.

## Equipment

Twenty desktop computers. Their hostname are **adp00**, **adp01**, **adp02**, ..., **adp19**.

Each computer has

* CPU: AMD Ryzen 5 3400G with Radeon RX Vega 11 Graphics (4 CPUs with 8 threads, and 11 internal GPUs)
* RAM: 32 GB
* Storage: 500 GB SSD (300 GB for `/home`)
* 21.5-inch screen
* Rechargable wireless keyboard
* Wireless optical mouse
* Available USB ports: 1 USB 3.1 Gen1 Type-A and 1 USB 3.1 Gen1 Type-C
* Audio ports: 1 headset[+mic] jack (3.5mm TRRS) and 1 microphone input jack (3.5mm TRS)

## User policy

To distinguish different computers, adhesive labels with their hostnames/numbers are stuck on the screens (e.g., "**adp00**"), wireless keyboards (e.g., "**00**" for adp00), and mouse devices (e.g., "**00**" for adp00).

## Software environment

The operating system is CentOS 7.

### software list

* [AstroImageJ](https://www.astro.louisville.edu/software/astroimagej/)
  * Version: 3.2.0
  * Launching command: `astroimagej`
* [Astrometry.net](http://astrometry.net/)
  * Version: 0.80
* [CASA](https://casa.nrao.edu/casa_obtaining.shtml)
  * Version: 5.6.1-8, 5.5.0-149
  * Users can use the command, `module load`, to load a specific version of CASA. For example, `module load CASA/5.6.1-8`
* [CARTA](https://cartavis.github.io/)
  * Version: 1.3
  * Launching command: `carta`
* [CLASS](https://www.iram.fr/IRAMFR/GILDAS/)
  * Version: 2020apr20a
  * Launching command: `class`, `greg`
* [Scisoft8](http://www.eso.org/sci/software/scisoft/Scisoft-contents.html) 
* [Starlink](http://starlink.eao.hawaii.edu/starlink/rsyncStarlink)