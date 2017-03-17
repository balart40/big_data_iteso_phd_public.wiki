# Welcome to the MANET in NS3 Wiki!

* **Site Map**
    * [Basic Manet Template code](#basic-manet-template)
        * We recommend you to review the code comments 
        * Also check any doubt at: https://www.nsnam.org/docs/release/3.25/doxygen/annotated.html
    * [Running the script](#running-the-script)
    * [Using Netanim to re-play NS3 simulation](#using-netanim-for-ns3-simulations-replay)
    * [Review of Basic Test template and dependencies step by step](https://github.com/balart40/big_data_iteso_phd_public/wiki/NS3-Arch-and-Test-Structure)
    * [Creating a new Wifi MAC model](#creating-a-new-wifi-mac-model)
    * [Links](#links)

<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>

## basic manet template
* Review it at the githubrepo: https://github.com/balart40/big_data_iteso_phd_public/blob/master/MANETs_on_NS3.cc

<br/>
<br/>
<br/>
<br/>
<br/>

## running the script
* By language
    * Python
        * ```./waf --pyrun src/flow-monitor/examples/wifi-olsr-flowmon.py --vis```
    * C++
        * For the case of our script which have command line options you can run it plainly or with command line options
        * ```./waf --run scratch/febalart_manet_v1 --vis```
        * or 
        * ```./waf –run “manet­2015 ­­nodespacing=50 ­­pktsize=100 ­­packetrate=500” --vis```

<br/>
<br/> 
<br/>

## using netanim for ns3 simulations replay
* When running the simulations you will see it on the PyViz visualizer as shown below
![](https://github.com/balart40/big_data_iteso_phd_public/blob/master/wikiImg/viz_check.png)
* nevertheless if u want to change node attributes as color, etc, one way is using netanim
* on the code you would need to follow the following methodology (there are others, here we mention one of those)
* First include the library
```C++ 
include "ns3/netanim-module.h"
```
* Then after instantiating the namespace of ns3, create a pointer to the animation interface API
```C++
AnimationInterface * anim = 0;
```
* Create a function where you will change nodes attributes
```C++
void modify ()
{
//pAnim->UpdateNodeColor (nodeId, color.r, color.g, color.b);
pAnim->UpdateNodeColor (0, 0, 255, 0); // green
}
```
* On the main function create the name of the xml file where the netanim commands will be stored so you can later replay them
```C++
std::string animFile = "dynamic_linknode.xml" ;  // Name of file for animation output
```
* Create the animation interface object and associate it to the xml you created
* use the function on the simulation via Simulator scheduling
```C++
anim = new AnimationInterface (animFile);
Simulator::Schedule (Seconds (1), modify);
```
* Finally delete the pointer before finishing simulation
```C++
delete anim;
```
* You can see a very good example of this in the NS3 documentation at:
    * https://www.nsnam.org/doxygen/colors-link-description_8cc_source.html
    * Or if you have it already installed at:
        * ns-allinone-3.25/ns-3.25/src/netanim/examples/colors-link-description.cc

<br/>

* After you run the test you will find that a file was created in the case of this example "dynamic_linknode.xml"  
* Now before continuing we must make sure you have installed the netanim tool  
* in your ns-allinone-3.25 directory go to the netanim directory as shown below  
![](https://github.com/balart40/big_data_iteso_phd_public/blob/master/wikiImg/netanimone.png)
```bash
cd netanim-3.107
```
* proceed to type the following commands in the following order
```bash
make clean
qmake NetAnim.pro
make
```
* After installation is done you can call the program by typing
```bash
./NetAnim
```
* If you are in the netanim directory, the netanim GUI should prompt as shown below
    * ![](https://github.com/balart40/big_data_iteso_phd_public/blob/master/wikiImg/netanimtwo.png)
* Then you need to load the xml file created as shown below
![](https://github.com/balart40/big_data_iteso_phd_public/blob/master/wikiImg/netanimloadxml.png)
* Finally you click play and see all the attributes you changed (color, etc) reflected in the replay
![](https://github.com/balart40/big_data_iteso_phd_public/blob/master/wikiImg/netanimsimreplay.png)
* From here you can play with the lines of the canvas, nodes size, and other options by placing the mouse over the icons

<br/>

## creating a new wifi mac model
* Before starting this sections a few links for additional support/documentation
* NS3 Documentation about creating a new model
    * https://www.nsnam.org/docs/manual/html/new-models.html
* NS3 Documentation about mofifying the wifi model
    * https://www.nsnam.org/docs/models/html/wifi-design.html#modifying-wifi-model
* Module Modification pdf tutorial file from the "Mobile Wireless Networks" course of the University of California: Riverside
    * http://www.cs.ucr.edu/~ycao009/Teaching_files/Module%20Modification.pdf
* Finally you can found also a little bit more of info at 
```bash
PathToYourNs3Distro/ns-allinone-3.25/ns-3.25/doc/build.txt
```
* As shown in the image below  
![](https://github.com/balart40/big_data_iteso_phd_public/blob/master/wikiImg/build.png)
* Below also the link of the build.txt file of the ns3.25-all-in-one distro
    * https://github.com/balart40/big_data_iteso_phd_public/blob/master/wikiImg/build.txt

<br/>

* **Example:** Create a new MAC
    * Will be a "copy-paste" of Adhoc
    * Will have a different name
* By this point you should know you will be creating a model in a module
* Go to your <path_to_NS3>/ns-allinone-3.25/ns-3.25/src/wifi/model/ directory
* Copy the adhoc-wifi-mac.h and adhoc-wifi-mac.cc with the new MAC model name as shown below
```bash
cp adhoc-wifi-mac.h essoa-wifi-mac.h
cp adhoc-wifi-mac.cc essoa-wifi-mac.cc
```
* For the new "essoa-wifi-mac*" files
    * replace all the name of the functions from adhocBLAH to essoaBLAH
        * meaning connstructors, destructors, etc.
    * Change the functions of the in your new essoa-wifi-mac no match your new MAC (Essoa vs Adhoc=
    * You would change for example the following functions
        * AdhocWifiMac::GetTypeId
        * AdhocWifiMac::AdhocWifiMac ()
        * AdhocWifiMac::~AdhocWifiMac ()
        * AdhocWifiMac::SetAddress (Mac48Address address)
        * AdhocWifiMac::Enqueue (Ptr<const Packet> packet, Mac48Address to)
        * AdhocWifiMac::SetLinkUpCallback (Callback<void> linkUp)
        * AdhocWifiMac::Receive (Ptr<Packet> packet, const WifiMacHeader *hdr)
    * For your new Essoa MAC as shown below
        * EssoaWifiMac::GetTypeId
        * EssoaWifiMac::EssoaWifiMac ()
        * EssoaWifiMac::~EssoaWifiMac ()
        * EssoaWifiMac::SetAddress (Mac48Address address)
        * EssoaWifiMac::Enqueue (Ptr<const Packet> packet, Mac48Address to)
        * EssoaWifiMac::SetLinkUpCallback (Callback<void> linkUp)
        * EssoaWifiMac::Receive (Ptr<Packet> packet, const WifiMacHeader *hdr)
* Basically everything that had "Adhoc" prefix would change to "Essoa"
    * You can see how the files would end at the link shown below:
    * https://github.com/balart40/big_data_iteso_phd_public/tree/master/modifyingModuleCreatingModel
* Now you have your "new model" now NS3 needs to know it exist, for that, you should change in the aforementioned files important lines like
    * NS_LOG_COMPONENT_DEFINE ("EssoaWifiMac");
    * static TypeId tid = TypeId ("ns3::EssoaWifiMac")
    * ifndef ESSOA_WIFI_MAC_H
    * define ESSOA_WIFI_MAC_H
* Also the compiler needs to know (the one you use with the command "./waf "
* For that you need to go to the MODULE directory in this case wifi
* That would be at: PATH_TO_YOUR_NS3_DISTRO/ns-allinone-3.25/ns-3.25/src/wifi/
* There you will find a file used for the compilation **wscript**, you would need to open it and modify it
* There you will "add" the *.cc files and the *.h you created so NS3 compile them
* The *.h header files will be added at a section that begins with the following format
```cpp
    headers = bld(features='ns3header')
    headers.module = 'wifi'
    headers.source = [
```
* ![](https://github.com/balart40/big_data_iteso_phd_public/blob/master/wikiImg/module_header_adding_section.png)
* You should add the header as shown below
* ![](https://github.com/balart40/big_data_iteso_phd_public/blob/master/wikiImg/module_header_adding.png)
* You will add the *.cc file at the section that begins with the following format
```cpp
def build(bld):
    obj = bld.create_ns3_module('wifi', ['network', 'propagation', 'energy'])
    obj.source = [
```
* ![](https://github.com/balart40/big_data_iteso_phd_public/blob/master/wikiImg/module_cc_adding_section.png)
* You should add your *.cc file as shown below
* ![](https://github.com/balart40/big_data_iteso_phd_public/blob/master/wikiImg/module_cc_adding.png)
* Before that go to your ns3 run directory and compile by using the waf command shown below
* "cd" to PATH_TO_YOUR_NS3_DISTRO/ns-allinone-3.25/ns-3.25/src/wifi/
* and type ./waf as shown below
```bash
./waf
````
* You should see that the compiler "grabs" your *.cc and *.h files and compiles them
* Now finally to see everything works fine, use a test to change the adhoc mac and use your new mac and run it

<br/>

## links
* Netanim example for NS3
    * http://installfights.blogspot.mx/2016/08/a-netanim-example-for-ns3.html
* Netanim3.107 wiki of ns3 
    * https://www.nsnam.org/wiki/NetAnim_3.107
* Net anim NS3 wiki
    * https://www.nsnam.org/wiki/NetAnim