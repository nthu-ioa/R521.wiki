# Astronomical Data Processing Computer Classroom (R521)

Welcome to the ADP Computer Classroom, operated by NTHU IoA.

## Equipment

Twenty desktop computers. Their hostname are **adp00**, **adp01**, **adp02**, ..., **adp19**.

Each computer has

* CPU: AMD Ryzen 5 3400G with Radeon RX Vega 11 Graphics (4 CPUs with 8 threads, and 11 internal GPUs)
* RAM: 32 GB
* Storage: 500 GB SSD (300 GB for `/home`)
* 21.5-inch screen
* Rechargeable wireless keyboard
![keyboard](keyboard.png)
* Wireless optical mouse (AA battery)
![mouse](mouse.png)
* Available USB ports: 1 USB 3.1 Gen1 Type-A and 1 USB 3.1 Gen1 Type-C
* Audio ports: 1 headset[+mic] jack (3.5mm TRRS) and 1 microphone input jack (3.5mm TRS)

To distinguish different computers, adhesive labels written with hostnames/numbers are stuck on the screens (e.g., "**adp00**"), wireless keyboards (e.g., "**00**" for adp00), and mouse devices (e.g., "**00**" for adp00).

## User Policy

1. Account
  * Each computer has one public account. The format is "**astroXX**", where "XX" is the number in the computers' hostnames. For example, computer "**adp00**" has a public account "**astro00**". Please contact Sheng-Jun Lin for the passwords.
  * A group of accounts can be created for any courses, workshops, or seminars. Please contact Sheng-Jun Lin.
2. Hardware
  * If you finish running your program and you are going to leave, please (1) turn off the computer, the **POWER** of keyboard and mouse, (2) move the computer, keyboard and mouse back to close to the wall.
  * 
3. Software
  * It is possible

## Software Environment

The operating system is CentOS 7.

### Software list

* [Analysis Utilities](https://casaguides.nrao.edu/index.php?title=Analysis_Utilities)
  * It has been installed into two Python (Anaconda) environments, `py3` and `py2`.
* [AstroImageJ](https://www.astro.louisville.edu/software/astroimagej/)
  * Version: 3.2.0
  * Launching command: `astroimagej`
* [Astrometry.net](http://astrometry.net/)
  * Version: 0.80
  * Launching commands: `solve-field`, etc.
* [CASA](https://casa.nrao.edu/casa_obtaining.shtml)
  * Version: 5.6.1-8, 5.5.0-149
  * Users should use the command, `module load`/`module unload`, to load/unload a specific version of CASA. For example, `module load CASA/5.6.1-8` and `module unload CASA/5.6.1-8`. Please don't load multiple versions at the same time.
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
  * Two Python environments has been created, `py3` (Python 3.7) and `py2` (Python 2.7).
  * Default environment is `py3`. Users can see the prefix in the terminal prompt: `(py3) [astro00@adp00 ~]$`
  * Switch to `py2`: `source activate py2`. Switch back to `py3`: `source activate py3`.
  * For the installed packages, please check `pip list`.
* [RADMC-3D](http://www.ita.uni-heidelberg.de/~dullemond/software/radmc-3d/description.html)
  * Version: 0.41
  * Launching command: `radmc3d`
  * The Python front-end, radmc3dPy, has been installed to two Python (Anaconda) environments, `py3` and `py2`.
* [Scisoft8](http://www.eso.org/sci/software/scisoft/Scisoft-contents.html) 
  * A group of data analysis tools. For example, ds9, Karma, Miriad, TOPCAT, etc.
* [SExtractor](https://www.astromatic.net/software/sextractor)
  * Launching commands: `sex`
* [Starlink](http://starlink.eao.hawaii.edu/starlink/rsyncStarlink)
  * Users should use `module load` to load Starlink; i.e., `module load Starlink`. However, users cannot unload Starlink because Starlink is activated by a setup script, that makes `module unload` invalid. Users can only open a new terminal to unload Starlink from the environment.
  * Please note that Starlink conflicts with CASA. Don't load both CASA and Starlink at the same time.