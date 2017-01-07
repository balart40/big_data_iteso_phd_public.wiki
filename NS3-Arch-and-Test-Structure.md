# Welcome to the NS3 Arch and NS3 Test Structure Wiki
## Here we will try to provide the minimum know-how to get your hands on, but also will provide you pointers to dig in more in case you want to

* **Site Map**
    * [Header Files](#header-files)
    * [Logging](#logging)
    * [Tracing](#tracing)
    * [Packet Capture tracing](#packet-capture-tracing)
    * [Creating Nodes](#creating-nodes)
    * [Physical and Mac Configuration](#physical-and-mac-configuration)
    * [Creating WifiNetDevices](#creating-wifinetdevices)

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
### header files
* As any C++ test you require the basic C++ headers to make your test work, below an example
```C++
#include "ns3/core-module.h"
#include "ns3/network-module.h"
#include "ns3/applications-module.h"
#include "ns3/mobility-module.h"
#include "ns3/stats-module.h"
#include "ns3/wifi-module.h"
#include "ns3/internet-module.h"
#include "ns3/olsr-module.h"
#include "ns3/netanim-module.h"

#include <iostream>
```
* But Where are they?
    * They are inside the ns-3.25 (depends on the version you installed) directory created after the build.
    * More specifically would be ns-3.25/src/ directory as shown below
    * ![](https://github.com/balart40/big_data_iteso_phd_public/blob/master/wikiImg/ns3_includes.png)
* Now there you will find only the headers (*.h) and code (*.cc) of the module, you won´t be able to find the <nameOfModule>-module.h.
    * That will be found at the YOURPATH/ns-allinone-3.25/ns-3.25/build
    * Below you will found two directories
    * The ns3 (which is often called as #include "ns3/aodv-module.h" in the code, there you will find the module-module.h file as shown below
        * ![](https://github.com/balart40/big_data_iteso_phd_public/blob/master/wikiImg/ns3_source_files_h.png)
    * The module will call the headers required, which will be linked with the *.cc files mentioned earlier
        * ![](https://github.com/balart40/big_data_iteso_phd_public/blob/master/wikiImg/aodv_moduleH.png)
    * The src directory will have the compiled .cc files of your module
        * ![](https://github.com/balart40/big_data_iteso_phd_public/blob/master/wikiImg/ns3_src.png)
        * ![](https://github.com/balart40/big_data_iteso_phd_public/blob/master/wikiImg/ns3_src_aodv.png)

### logging
* You usually will find a logging component as shown below
```C++
NS_LOG_COMPONENT_DEFINE ("febalart_manet_v1");
```
* This will basically declares a logging component called febalart_manet_v1 that allows you to enable and disable console message (meaning in the terminal) logging by reference to the name
* Now you can declare the level of verbosity you can see in the console by the following command
* Below a table of the available verbosity options

| Level         | Description                     | Associated Macro| Enable it with    |
| ------------- |:-------------------------------:|:---------------:|------------------:|
| LOG_ERROR     | Log error messages              | NS_LOG_ERROR    | LOG_LEVEL_ERROR   |
| LOG_WARN      | Log warning messages            | NS_LOG_WARRN    | LOG_LEVEL_WARN    |
| LOG_DEBUG     | Log relatively rare/debug       | NS_LOG_DEBUG    | LOG_LEVEL_DEBUG   |
| LOG_INFO      | Log informational messages      | NS_LOG_INFO     | LOG_LEVEL_INFO    |
| LOG_FUNCTION  | Log msgs describing fn called   | NS_LOG_FUNCTION | LOG_LEVEL_FUNCTION|
| LOG_LOGIC     | Log msgs describing logical flow| NS_LOG_LOGIC    | LOG_LEVEL_LOGIC   |
| LOG_ALL       | Log everything above            | No macro        | LOG_LEVEL_ALL     |

* For with the configuration shown below
```C++
LogComponentEnable ("febalart_manet_v1", LOG_LEVEL_INFO);
```
* Will enable the Log info of: NS_LOG_INFO, NS_LOG_DEBUG, NS_LOG_ERROR macros
*  You can also provide unconditional logging macro that is always displayed with NS_LOG_UNCOND, for example see the example shown below
```C++
NS_LOG_UNCOND ("Received one packet! I am node "<<socket->GetNode ()->GetId ());
```
* The above would show a message in your terminal with the string shown

### tracing
* Below two options we provide to trace
* Basically this will wrap the low-level tracing system to trace packts, and for debug in a *.tr file
```C++
AsciiTraceHelper ascii;
pointToPoint.EnableAsciiAll (ascii.CreateFileStream ("myfirst.tr"));
````
* Another way also could be
```C++
   std::string tr_name ("wifi-simple-adhoc");
   AsciiTraceHelper ascii;
   Ptr<OutputStreamWrapper> osw;
   osw = ascii.CreateFileStream ( (tr_name + ".tr").c_str());
   wifiPhy.EnableAsciiAll (osw);
```
* For more information regarding parsing and understanding the traces see the links section
<br\>

### packet capture tracing
* NS3 provides a feature to traces the packest in a .pcap (acronym for packet capture)
* Depending of the helper you used to create your net devices you will use the **EnablePcap** or **EnablePcapAll**
```C++
wifiPhy.EnablePcap ("febalart_manet_v1", devices);
pointToPoint.EnablePcapAll ("second");
csma.EnablePcap ("second", csmaDevices.Get (1), true);
```
* To parse the pcap files just use the following command
```bash
tcpdump -nn -tt -r MANET-0-0.pcap
```
* You should see something as shown below
* ![](https://github.com/balart40/big_data_iteso_phd_public/blob/master/wikiImg/pcap_tracing.png)
* Also you can use wireshark
* Install wireshark as shown below
```bash
apt-get update
sudo apt-get install wireshark
```
* For more info about wireshark see the links section
<br\>

### **creating nodes**
* The first thing you need to do to build any kind of network is to have nodes and you do that by the following command
* It will instantiate a [NodeContainer](https://www.nsnam.org/doxygen/classns3_1_1_node_container.html) objects which basically hold the multiple Ptr<[Node](https://www.nsnam.org/doxygen/classns3_1_1_node.html)> which are used to refer to the nodes
```C++
NodeContainer c;
c.Create (2);
```
<br\>
* At this point you just have created nodes
    * ![](https://github.com/balart40/big_data_iteso_phd_public/blob/master/wikiImg/ns3_nodes_I.png)
* But they are just empty "hulls", empty structures with anything on it, no PHY, no MAC, no nothing...
    * ![](https://github.com/balart40/big_data_iteso_phd_public/blob/master/wikiImg/n3_nodes_II.png)
    * ![](https://github.com/balart40/big_data_iteso_phd_public/blob/master/wikiImg/ns3_nodes_IV.png)
<br\>

### **physical and mac configuration**
* There are several orders in which you can do this, we will present you the one we use as default
* The [**wifiHelper**](https://www.nsnam.org/doxygen/classns3_1_1_wifi_helper.html)
    * Will help you to create WifiNetDevices (we will see about this in the further sections)

```C++
WifiHelper wifi = WifiHelper::Default ();
wifi.SetStandard (WIFI_PHY_STANDARD_80211g);
```

* For now help you to configure two important things
    * **The standard**

| **Standard**                   | **Description**                                      |
| ------------------------------ |:----------------------------------------------------:|
| WIFI_PHY_STANDARD_80211a       | OFDM PHY for the 5 GHz band (Clause 17)              |
| WIFI_PHY_STANDARD_80211b       | DSSS PHY (Clause 15) and HR/DSSS PHY (Clause 18)     | 
| WIFI_PHY_STANDARD_80211g       | ERP-OFDM PHY (Clause 19, Section 19.5)               |
| WIFI_PHY_STANDARD_80211_10MHZ  | OFDM PHY for the 5 GHz band (Clause 17 with 10 MHz channel bandwidth)|
| WIFI_PHY_STANDARD_80211_5MHZ   | OFDM PHY for the 5 GHz band (Clause 17 with 5 MHz channel bandwidth) |
| WIFI_PHY_STANDARD_holland      | This is intended to be the configuration used in this paper: Gavin Holland, Nitin Vaidya and Paramvir Bahl, "A Rate-Adaptive MAC Protocol for Multi-Hop Wireless Networks", in Proc. |
| WIFI_PHY_STANDARD_80211n_2_4GHZ| HT OFDM PHY for the 2.4 GHz band (clause 20)         |
| WIFI_PHY_STANDARD_80211n_5GHZ  | HT OFDM PHY for the 2.4 GHz band (clause 20)         |
| WIFI_PHY_STANDARD_80211ac      | VHT OFDM PHY (clause 22)                             |

* Besides the standard you can set the rate control and other attributes via the *Remote Station Manager
    * Holds per-remote station state, the state in this class is used to keep track of association status if we are in an infrastructure network and to perform the selection of tc parameters on a per-packet basis
    * You can setup the control rate algorithm

| **Rate Control Algorithm**     | **Description**                                      |
| ------------------------------ |:----------------------------------------------------:|
| ns3::MinstrelHtWifiManager     | Implementation of Minstrel HT Rate Control Algorithm | 
| ns3::MinstrelWifiManager       | Implementation of Minstrel Rate Control Algorithm    |
| ns3::AparfWifiManager          | APARF power and rate control algorithm               |
| ns3::ArfWifiManager            | ARF (Automatic Rate Fallback) - Default in WifiHelper|
| ns3::AarfcdWifiManager         | Auto Rate fallback algorithm (CD-Collission Detection|
| ns3::RraaWifiManager           | Robust Rate Adaptation Algorithm                     |
| ns3::ParfWifiManager           | PARF Rate control Algorithm                          |
| ns3::IdealWifiManager          | Ideal rate control algorithm, similar to RBAR        |
| ns3::OnoeWifiManager           | Default for madwifi driver,  by Atsushi Onoe         |
| ns3::AmrrWifiManager           | AMRR rate control algorithm by M Lacage              |
| ns3::CaraWifiManager           | Collision Aware Rate Adaptation                      |
| ns3::AarfWifiManager           | Adaptation ARF                                       |

* You can setup the rate control algorithm with the command below
```C++
 wifi.SetRemoteStationManager ("ns3::ArfWifiManager");
```

* The MAC
    * Now we will need to setup the MAC for that we have the following MAC helpers

| **MAC helper**                 | **Description**                                       |
| ------------------------------ |:-----------------------------------------------------:|
| NqosWaveMacHelper              | Non Quality Of servive, Inherits from WifiMacHelper   | 
| NqosWifiMacHelper              | Inherits from WifiMacHelper                           |
| QosWaveMacHelper               | Quality of Service, Inherits from WifiMacHelper       |
| QosWifiMacHelper               | Inherits from WifiMacHelper                           |
| VhtWifiMacHelper               | VHT-enabled MAC layer, QosWifiMacHelper->WifiMacHelper| 
| WifiMacHelper                  | Create MAC layers for ns3::WifiNetDevice              |

* So you create the MAC instantiation with the following command as an example
```C++
WifiMacHelper wifiMac;
```
* This will have default a AdhocWifiMac and Qos Supported as default but you can setup manually with the following commands
```
wifiMac.SetType ("ns3::AdhocWifiMac","QosSupported", BooleanValue (false));
```
* Other WifiMac available are

| **MAC Type**                   | **Description**                                         |
| ------------------------------ |:-------------------------------------------------------:|
| ns3::ApWifiMac                 | Access Point-state machine RegularWifiMac->WifiMac      |
| ns3::StaWifiMac                | Station Wifi MAC RegularWifiMac->WifiMac                |
| ns3::AdhocWifiMac              | Ad-hoc Wifi MAC RegularWifiMac->WifiMac                 |
| ns3::RegularWifiMac            | Base class for all MAC-level Wifi objs WifiMac(DCA,EDCA)|
| ns3::WifiMac                   | Base class for all MAC-level Wifi objets                | 

* then we will need to create the PHY objects, we only have two helpers which both inherits from the WifiPhyHelper Class
    * YansWifiPhyHelper (Yet Another Network Simulator: http://cutebugs.net/files/wns2-yans.pdf)
        * Here Pcap and ascii traces can be enabled
    * SpectrumWifiPhyHelper
        * PHY objects for the spectrum model
* Therefore the usual configuration is shown below
```C++
YansWifiPhyHelper wifiPhyHelper = YansWifiPhyHelper::Default ();
````
* For more info about the YansWifiPhyHelper you can go [**HERE**](https://www.nsnam.org/docs/release/3.26/models/html/wifi-user.html#yanswifichannelhelper)
* Now you will need to connect the PHY objects to a channel, for that you need to create the channel object as well
     * YansWifiChannelHelper
     * SpectrumChannelHelper
* The object creation is done as shown below
```C++
YansWifiChannelHelper wifiChannelHelper = YansWifiChannelHelper::Default ();
Ptr<WifiChannel> wifiChannel = wifiChannelHelper.Create ();
```
* And finally you can connect the phy objects with the channel
```C++
wifiPhyHelper.SetChannel (wifiChannel);
```
* The channel Helper also have the following items
* The PropagationLossModel, the propagation models available are

| **Propagation Model**              | **Description**                                      |
| ---------------------------------- |:----------------------------------------------------:|
| [ns3::BuildingsPropagationLossModel](https://www.nsnam.org/doxygen/classns3_1_1_buildings_propagation_loss_model.html#details)| Propagation Phenomena in presence of buildings              |
| [ns3::Cost231PropagationLossModel](https://www.nsnam.org/doxygen/classns3_1_1_cost231_propagation_loss_model.html) | COST-Hata Model | 
| [ns3::FixedRssLossModel](https://www.nsnam.org/doxygen/classns3_1_1_fixed_rss_loss_model.html)| Return a constant received power level independent of the transmit power. The received power is constant independent of the transmit power. The user must set received power level through the Rss attribute or public SetRss() method. Note that if this loss model is chained to other loss models via SetNext() method, it can only be the first loss model in such a chain, or else it will disregard the losses computed by loss models that precede it in the chain.   |
| [ns3::FriisPropagationLossModel](https://www.nsnam.org/doxygen/classns3_1_1_friis_propagation_loss_model.html)| a Friis propagation loss model    |
| [ns3::ItuR1238PropagationLossModel](https://www.nsnam.org/doxygen/classns3_1_1_itu_r1238_propagation_loss_model.html)| This class implements the ITU-R 1238 propagation loss model. |
| [ns3::ItuR1411LosPropagationLossModel](https://www.nsnam.org/doxygen/classns3_1_1_itu_r1411_los_propagation_loss_model.html)|This class implements the ITU-R 1411 LOS propagation model for Line-of-Sight (LoS) short range outdoor communication in the frequency range 300 MHz to 100 GHz. |
| [ns3::ItuR1411NlosOverRooftopPropagationLossModel](https://www.nsnam.org/doxygen/classns3_1_1_itu_r1411_nlos_over_rooftop_propagation_loss_model.html)| This class implements the ITU-R 1411 LOS propagation model for Non-Line-of-Sight (NLoS) short range outdoor communication over rooftops in the frequency range 300 MHz to 100 GHz.|
| [ns3::JakesPropagationLossModel](https://www.nsnam.org/doxygen/classns3_1_1_jakes_propagation_loss_model.html) | a Jakes narrowband propagation model.|
| [ns3::Kun2600MhzPropagationLossModel](https://www.nsnam.org/doxygen/classns3_1_1_kun2600_mhz_propagation_loss_model.html) | Empirical propagation model for the 2.6 GHz frequency|
| [ns3::LogDistancePropagationLossModel](https://www.nsnam.org/doxygen/classns3_1_1_log_distance_propagation_loss_model.html) | [A log distance propagation model](https://www.nsnam.org/doxygen/classns3_1_1_log_distance_propagation_loss_model.html#details) |
| [ns3::MatrixPropagationLossModel](https://www.nsnam.org/doxygen/classns3_1_1_matrix_propagation_loss_model.html) | The propagation loss is fixed for each pair of nodes and doesn't depend on their actual positions. This is supposed to be used by synthetic tests. Note that by default propagation loss is assumed to be symmetric. |
| [ns3::NakagamiPropagationLossModel](https://www.nsnam.org/doxygen/classns3_1_1_nakagami_propagation_loss_model.html) | Nakagami-m fast fading propagation loss mode |
| [ns3::OkumuraHataPropagationLossModel](https://www.nsnam.org/doxygen/classns3_1_1_okumura_hata_propagation_loss_model.html)| this class implements the Okumura Hata propagation loss model |
| [ns3::RandomPropagationLossModel](https://www.nsnam.org/doxygen/classns3_1_1_random_propagation_loss_model.html) | The propagation loss follows a random distribution. |
| [ns3::RangePropagationLossModel](https://www.nsnam.org/doxygen/classns3_1_1_range_propagation_loss_model.html) | The propagation loss depends only on the distance (range) between transmitter and receiver.The single MaxRange attribute (units of meters) determines path loss. Receivers at or within MaxRange meters receive the transmission at the transmit power level. Receivers beyond MaxRange receive at power -1000 dBm (effectively zero |
| [ns3::ThreeLogDistancePropagationLossModel](https://www.nsnam.org/doxygen/classns3_1_1_three_log_distance_propagation_loss_model.html) | [A log distance path loss propagation model with three distance fields.](https://www.nsnam.org/doxygen/classns3_1_1_three_log_distance_propagation_loss_model.html#details) |
| [ns3::TwoRayGroundPropagationLossModel](https://www.nsnam.org/doxygen/classns3_1_1_two_ray_ground_propagation_loss_model.html) | a Two-Ray Ground propagation loss model ported from NS2|

* Therefore you can add the propagation as shown in the examples below
* Example 1: Here rss is provided by the user via command line or you can define de variable on your code

```C++
wifiChannel.AddPropagationLoss ("ns3::FixedRssLossModel","Rss",DoubleValue (rss));
wifiChannel.AddPropagationLoss ("ns3::FriisPropagationLossModel", "Frequency", DoubleValue (5e9));
wifiChannel.AddPropagationLoss ("ns3::FriisPropagationLossModel");
wifiChannel.AddPropagationLoss ("ns3::RangePropagationLossModel"); //wireless range limited to 5 meters!
```

* Also you can set the SetPropagationDelay, the propagation delay models available are

| **Propagation Delay**          | **Description**                                       |
| ------------------------------ |:-----------------------------------------------------:|
| [ns3::ConstantSpeedPropagationDelayModel](https://www.nsnam.org/doxygen/classns3_1_1_constant_speed_propagation_delay_model.html)| the propagation speed is constant | 
| [ns3::RandomPropagationDelayModel](https://www.nsnam.org/doxygen/classns3_1_1_random_propagation_delay_model.html)| the propagation delay is random|

* This can be setup by the following command
```C++
wifiChannel.SetPropagationDelay ("ns3::ConstantSpeedPropagationDelayModel");
```

### creating wifinetdevices
* Finally we will put together the MAC, de PHY with the nodes via NetDeviceContainer
```C++
//NetDeviceContainer wifiContainer = WifiHelper::Install (wifiPhyHelper, wifiMac, c);
NetDeviceContainer wifiContainer = wifi.Install (wifiPhyHelper, wifiMac, c);
```

* So Finally we have our wifiNetDevice, looking back to the empty definition of nodes we have, now you could see it as shown below
    * ![](https://github.com/balart40/big_data_iteso_phd_public/blob/master/wikiImg/wifiNetDeviceMine.png)
* A more detailed diagram is provided by the NS3 documentation at: https://www.nsnam.org/docs/models/html/wifi-design.html
    * ![](https://github.com/balart40/big_data_iteso_phd_public/blob/master/wikiImg/wifiNetDeviceNs3.png)  
<br\>
<br\>
<br\>
<br\>
* **Pointers or Links**
    * Info about the **headers**
        * https://www.nsnam.org/docs/release/3.26/tutorial/html/building-topologies.html#building-a-bus-network-topology
    * Info about the **Logging**
        * https://www.nsnam.org/docs/release/3.26/tutorial/html/tweaking.html
    * Parsing ASCII .tr **traces** file
        * https://www.nsnam.org/docs/release/3.26/tutorial/html/tweaking.html#parsing-ascii-traces
    * Info about Wireshark
        * http://www.wireshark.org/
    * **wifinetdevice** user documentation
        * https://www.nsnam.org/docs/release/3.26/models/html/wifi-user.html
    * List of all traces
        * https://www.nsnam.org/docs/release/3.19/doxygen/group___trace_source_list.html
    * Information about packets
        * https://www.nsnam.org/docs/models/html/packets.html


