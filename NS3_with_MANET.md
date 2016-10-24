# Welcome to the MANET in NS3 Wiki!

* **Site Map**
    * [Basic Manet Template code](#basic-manet-template)
        * We recommend you to review the code comments 
        * Also check any doubt at: https://www.nsnam.org/docs/release/3.25/doxygen/annotated.html
    * [Running the script](#running-the-script)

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
## basic manet template
* Review it at the githubrepo: https://github.com/balart40/big_data_iteso_phd_public/blob/master/MANETs_on_NS3.cc

<br\>
<br\>
<br\>
<br\>
<br\>

## running the script
* By language
    * Python
        * 
```bash 
./waf --pyrun src/flow-monitor/examples/wifi-olsr-flowmon.py --vis
```
    * C++
        * For the case of our script which have command line options you can run it plainly or with command line options
        * ```bash ./waf --run scratch/febalart_manet_v1 --vis```
        * or 
        * ```bash ./waf –run “manet­2015 ­­nodespacing=50 ­­pktsize=100 ­­packetrate=500” --vis```