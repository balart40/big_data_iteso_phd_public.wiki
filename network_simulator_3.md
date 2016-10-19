# Welcome to the Network Simulator 3 Wiki to build MANETs projects!

* **Site Map**
    * [Requirements](#requirements)
    * [Installation](#installation)
    * [Manets on NS3](https://github.com/balart40/big_data_iteso_phd_public/wiki/NS3_with_MANET)
    * [Links](#links)
    * [Acronyms](#acronyms)

<br\>
<br\>
<br\>
<br\>
<br\>
<br\>
<br\>
<br\>
<br\>
<br\>
<br\>
<br\>
<br\>
<br\>
<br\>
<br\>
<br\>
<br\>
<br\>
<br\>
<br\>
<br\>

## requirements
* Operating System
     * The information placed here was obtained by using **ubuntu 14.04 LTS**
* NS3 version
     * The NS3 version we were able to run in the aforementioned OS was **NS3.25**
     * To get the ns3.25 all in one version u can do it via ubuntu command line
```bash
wget http://www.nsnam.org/release/ns-allinone-3.25.tar.bz2
```
* Then decompress the file and enter to the directory created after extraction
<br\>
<br\>

## installation
* Steps to Install
    * Install ubuntu 14.04 LtS
    * After having ubuntu  installed in your virtual box, a lot of packages would be required to be installed
        * Then follow the steps provided in this link: https://www.nsnam.org/wiki/Installation#Ubuntu.2FDebian
    * Download N3.25 all in one
        * By internet if your ubuntu has internet connection: http://www.nsnam.org/release/ns-allinone-3.25.tar.bz2
        * Or command line
```bash
wget http://www.nsnam.org/release/ns-allinone-3.25.tar.bz2
```
* Then extract the compressed file and go to the directory of the uncompressed file
    * You should see something as shown below:
    * ![](https://github.com/balart40/big_data_iteso_phd_public/blob/master/wikiImg/build.png)
    * There are several ways to install ns3 we will provide you two, the recommended one to get started and the completed one
```bash
./build.py
and
./build.py --enable-tests --enable-examples
```
* The first one is the basic build, the second compile examples and additional tests.
    * After installation you should see a summary of modules that were successfully installed and the ones that didn´t
    * ![](https://github.com/balart40/big_data_iteso_phd_public/blob/master/wikiImg/build_done.png) 
    * After that you should see that a new directory has been created called "ns-3.25"
    * Go there and you should find something as shown below
    * ![](https://github.com/balart40/big_data_iteso_phd_public/blob/master/wikiImg/waf.png)
    * to see the configuration of installation or see what is missing to install use the waf command
```bash
./waf configure
```
* Now that we have everything in place we need to check if NS3 is working as well as the graphic interface for that go to the directory in which the **waf** file is and type the following command (of an existing test in the repo)
```bash
./waf --pyrun src/flow-monitor/examples/wifi-olsr-flowmon.py --vis
```
* After that you should see a graphic interface, click on the **"simulate"** as shown below
    * ![](https://github.com/balart40/big_data_iteso_phd_public/blob/master/wikiImg/viz_check.png)
<br\>
<br\>

## links
* NS3 Page
    * https://www.nsnam.org
* NS3 Installation page
    * https://www.nsnam.org/wiki/Installation
* NS3 Visualizer Check
    * https://www.nsnam.org/wiki/PyViz
* NS3 simulations
    * http://ns3simulation.com/ns3-manet-simulation/
* Get NS3.25 all in one
    * https://www.nsnam.org/docs/release/3.25/tutorial/html/getting-started.html
    * http://www.nsnam.org/release/ns-allinone-3.25.tar.bz2
* NS3.25 Documentation Links
    * https://www.nsnam.org/docs/release/3.25/tutorial/
    * https://www.nsnam.org/docs/release/3.25/manual/singlehtml/index.html
    * https://www.nsnam.org/docs/release/3.25/models/singlehtml/index.html
    * https://www.nsnam.org/docs/release/3.25/doxygen/index.html
* MANET on NS3 video
    * https://www.youtube.com/watch?v=6efuGOrcF_g
    * https://www.youtube.com/channel/UCVtMwnKc3h5jc-9oEtaCf3A
* Installing NS3 on MAC OS
    * https://www.youtube.com/watch?v=FFNvFzSmgIg
* Very Helpful page of Oslo University with presentations and MANET on NS3 code
    * http://www.uio.no/studier/emner/matnat/ifi/INF5090/h15/timeplan/handouts/

<br\>
<br\>
<br\>
<br\>
<br\>
<br\>
<br\>
<br\>

## acronyms

| Acronym       | Description                   | Link                              |
| ------------- |:-----------------------------:| ---------------------------------:|
| WAF           |  [No meaning :P](https://groups.google.com/forum/#!topic/waf-users/k20V4G5u_Pw)                             |  https://en.wikipedia.org/wiki/Waf|
| PDU           |  Protocol/Packet Data Unit    |    NA                             |
| PSDU          |  Protocol service Data Unit   |    NA                             |
| NA            |  NA                           |    NA                             |
| NA            |  NA                           |    NA                             |
| NA            |  NA                           |    NA                             |
| NA            |  NA                           |    NA                             |
| NA            |  NA                           |    NA                             |