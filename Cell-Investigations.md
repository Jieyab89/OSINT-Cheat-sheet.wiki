# OSINT Cell or Phone Number Profiling 

Before you read the artcile. recommended to read this first [All of About SIGINT](https://github.com/Jieyab89/OSINT-Cheat-sheet/wiki/All-About-SIGINT-Signal-Intelligence)

_NOTES: Everything in my repository is for educational purposes, I am not responsible for misuse (take your own risk). In the world of OSINT is a gray area so I don't want to get involved in your problems, I aim to provide education for everyone_

Tracking a phone or cell number is very difficult only for the authorities, you cannot do it because there is no access to data and information from these protocols such as GSM, LTE, UMTS and law then ethic. You can do that but in a small radius or frequency (certain), as for networks such as 4G, LTE, 5G have encryption so it is difficult to intercept. For example 

**HackRF:** HackRF One is an SDR (Software-Defined Radio) device that can capture and transmit signals from 1 MHz to 6 GHz. This means it can capture signals from most radio frequencies used in mobile communications, including GSM, UMTS, LTE, and 5G. HackRF is more advanced and has a wider frequency range compared to RTL-SDR, as well as transmission capabilities, allowing for further experimentation

**RTL-SDR:** RTL-SDR is a more affordable SDR receiver and generally works in a frequency range from about 500 kHz to 1.7 GHz. This allows RTL-SDRs to capture many radio signals, including some cellular frequencies such as GSM and some 3G/4G frequencies. However, as the frequency range is more limited, RTL-SDRs may not be able to capture all the higher frequencies used in the latest protocols such as 5G

On this case you can use like sigploit for simulation or other tool, you can see on the refference on the bottom 

*There is hardware like bladerf. List of hardware 

- [OSINT-Cheat-sheet-osint-for-red-team](https://github.com/Jieyab89/OSINT-Cheat-sheet#osint-for-red-team)
- [RFSec-ToolKit](https://github.com/cn0xroot/RFSec-ToolKit?tab=readme-ov-file) 
- [osmocom](https://osmocom.org/projects/baseband/wiki/Hardware)

## What You Can Do?

You can perform several techniques to profile a phone number, note that this is not tracking a location in real time but you can find information about the phone number such as who owns it? Where are they registered? Is this number still active? If you find a number then you can do as below:

1. Phone number lookup like reverse phone number and other 
2. Check the contact name on the phone book (yellow pages), get contact, true call or other 
3. Check the e wallet 
4. Check the reset password on social media or email address 
5. HLR lookup
6. SMS Ping 
7. Fraud checking
8. Try search on data breach or data broker 
9. Dork the phone number 
10. Search phone number on social media 
11. Carrier info such as what is provider, MNC, MCC and country 
12. Check bank register on their phone number
13. Lookup on Telegram account or other platform sosial media (maybe you can use bot, or search manual on each platform)
14. Chek the digits phone number where comes from? For example, Indonesian Semarang on the island of Central Java or a phone number from a government or private institution, each phone number have a pattern from city, country  
15. Check on OSINT platform tools (in my case there is a unique you can found the owner phone number or information about the phone number in OSINT tools)

Getting interruptions from phone numbers?

I know everyone has experienced this, such as scam calls, chat bots, spam chats and other things. Here are

1. Block the phone number
2. Change the privacy in the settings of each application or your smartphone, so that unrecognized phone numbers cannot contact you
3. Report it to the relevant parties such as the platform or law enforcement
4. Counter attack in the same way or eliminate the account e.g massive report, spam call 
5. Temporary enable air plane mode 
6. Disable 2G and 3G signal mode this available on each device 

## Does smartphone security help avoid phone number tracking?

Hmmmmmm, Security settings on smartphones, such as Apple’s Lockdown Mode on iPhones or other brand, focus primarily on client-side protections. These include blocking malicious web scripts, restricting app permissions, disabling invasive tracking features, preventing unknown contacts or numbers from reaching the user, and requiring explicit privacy permissions for each app.

However, these settings do not provide complete protection. As long as you are connected to a mobile network (internet or GSM), your location can still be tracked. Despite differences in network technologies used in each country — such as UMTS (3G), LTE (4G), or NR (5G) — tracking remains possible depending on infrastructure and regulations

Moreover, your phone number can still be profiled through third-party services like GetContact, Truecaller, and others, even without your explicit consent

# What is SIM card?

![Sim card](https://assets.pikiran-rakyat.com/crop/0x0:0x0/703x0/webp/photo/2021/10/06/3336652715.jpg)

A SIM card (Subscriber Identity Module or Subscriber Identification Module; lit: “Subscriber Identity Module” or ‘Subscriber Identification Module’) is an internal integrated circuit (ICC) physical electronic device that securely identifies and authenticates between a user and a wireless carrier. The subscriber is identified with an IMSI, International Mobile Subscriber Identity, and phone number

## What is ICCID in SIM and eSIM?

ICCID - Integrated circuit card identifierICCID stands for Integrated Circuit Card Identification, which is a unique serial number that identifies a SIM card. It can be seen on the back of the sim card, there are 19-22 digits 

## Types of SIM Cards

### GSM

GSM technology stands for Global System for Mobiles, and its foundation can be credited to Bell Laboratories in the 1970s. This technology uses a circuit-switched system and divides each signal of 200 kHz into 8 time slots of 25 kHz, operating in the 900 MHz, 800 MHz, and 1.8 GHz bands. It utilizes narrowband transmission techniques—essentially Time Division Multiple Access (TDMA). Data transfer speeds vary from 64 kbps to 120 kbps.

### CDMA

CDMA stands for Code Division Multiple Access, which describes a communication channel principle that uses spread-spectrum technology and a special encoding scheme, which is a combination of time division multiplexing and frequency division multiplexing.

## What is eSIM?

eSIM or digital SIM is a technology that allows users to use mobile plans without the need to use a physical SIM card. eSIM is a chip that is embedded directly inside an electronic device, such as a smartphone or tablet. Some of the advantages of eSIM compared to a physical SIM card include: 

1. No need to change SIM cards to change numbers 

2. Can store multiple carrier profiles in one device 

3. Easier to switch between networks 

4. Higher security as there is no risk of physical card loss or theft 

5. Smoother connectivity when traveling or using multiple services simultaneously

## How SIM Cards Work

One of the most important functions of a SIM card is to identify you as the original subscriber. So, when you make a call, send a text, or share photos or videos, the SIM informs the phone which network is being used. It also informs the network to bill you for the services you use

This is possible thanks to the IMSI (International Mobile Subscriber Identity) number and an authentication key that validates the IMSI. Think of this as your login details

When you turn on your phone, the IMSI is retrieved from the SIM and sent to your network. Your network then looks up the IMSI in its internal database and also retrieves your IMSI's authentication key

## Functions of a SIM Card

**Identifying Customers**

The IMSI programmed on the SIM card serves as the customer’s identity. Each IMSI is mapped to a phone number and stored in the HLR (Home Location Register) to allow the customer to be identified

**Customer Authentication**

This is the process where, using authentication algorithms on the SIM card, a unique response is provided by each customer based on the IMSI (stored on the SIM) and RAND (provided by the network). By matching this response with a value calculated by the network, legitimate customers gain access to the network and can use services from the mobile service provider. The SIM card becomes a key feature for mobile operation

**Storage**

It stores phone numbers and SMS messages

**Applications**

The SIM Toolkit or the GSM 11.14 standard enables the creation of applications on the SIM, providing basic information about requests and more

## Functions of the PIN on a SIM Card

![image](https://github.com/user-attachments/assets/9f658ca0-c1ce-431d-970a-fb0bdb11f960)

In the image of the SIM card above, you will see it divided into several parts. Did you know that each individual part, called a pin, has its own function?

**Pins on a SIM Card**

**C1 - VCC (Power)**

Function: Provides power supply to the chip inside the SIM card. Without VCC, the chip will not function

**C2 - RST (Reset)**

Function: Used to reset the SIM chip. If the chip needs to be restarted, this reset signal initiates the process

**C3 - CLK (Clock)**

Function: Provides a clock signal for the chip, helping to synchronize internal operations and communication with the mobile device

**C4 - D+ (USB PAD OPTIONAL)**

Function: This pin is for data communication, specifically in USB interface. This pin is optional and can be used if the SIM card supports USB connection

**C5 - GND (Ground)**

Function: Provides a ground path necessary to complete the electrical circuit, ensuring that the device operates safely and stably

**C6 - VPP (Voltage Programming Power)**

Function: Supplies additional power required during the programming of the chip SIM. Typically used when the SIM card is manufactured or updated

**C7 - I/O (Input / Output)**

Function: This pin is used for data communication between the SIM card and the mobile device. It allows the exchange of information, such as sending and receiving data

**C8 - D- (USB PAD OPTIONAL)**

Function: Similar to D+, this is another data communication pin for the USB interface. It is also optional and used if the SIM card supports USB connection

**SIM card in nutshell**

Each pin on a SIM card has a specific function that contributes to the operation and communication between the SIM card and the mobile device. These pins enable the SIM card to perform its tasks in user identification, authentication, and data storage

# What is HLR?

The Home Location Register (HLR) is a database that contains data related to customers authorized to use the Global System for Mobile Communications (GSM) network

Some of the information stored in the HLR includes the International Mobile Subscriber Identity (IMSI) and the International Mobile Subscriber Directory Number (MSISDN) of each subscription

## So HLR in a nutshell

HLR is a mobile network information database. HLR is an integral component of GSM, CDMA, and TDMA networks. This method is not a method for tracking location, but rather the area where a cellphone number comes from based on a unique code set by each cellular operator

## Is that accurate?

HLR will never be accurate. HLR will only show the location of the city where the number was issued or registered, not the location where we are now

# So what HLR for?

1. HLR is updated whenever the SIM is transferred to another location area

2. HLR also plays a crucial role in the delivery of Short Message Service (SMS) messages

3. Before an SMS company forwards a message to the intended recipient, it scans through the HLR to find the recently used Mobile Switching Center (MSC)

4. If the target MSC reports that the recipient's phone is unavailable, a message waiting flag is set in the HLR

5. If the recipient appears in another MSC (for example, when traveling to another city), they still receive the message because the MSC notifies the HLR once the recipient is detected within its jurisdiction

6. Other mobile components actively working with the HLR include the Gateway Mobile Switching Center (G-MSC), Visitor Location Register (VLR), and Authentication Center (AUC)

# What is IMSI? 

The IMSI uniquely identifies each Subscriber Identity Module (SIM) and serves as the primary key for each record in the HLR

# What is MSISDN

MSISDN (also known as Mobile Station International Subscriber Directory Number aka phone number) is a list of telephone numbers for each subscription e.g +62XXXXXXXXXX

# What is IMEI?

![Imei](https://cdn.rri.co.id/berita/1/images/1690620141049-images_-_2023-07-29T154214.134/1690620141049-images_-_2023-07-29T154214.134.jpeg)

IMEI (International Mobile Equipment Identity) is a unique serial number consisting of a 15-digit number used to identify mobile telecommunication devices, such as cell phones, tablets, and handheld computers. IMEI has several functions, including: 

1. Activating GSM networks 

2. Blocking lost or stolen devices 

3. Ensuring the legality of telecommunication devices 

4. Knowing complete information about the cell phone, such as type, brand, and production date 

5. Checking the warranty period of the device 

## Can IMEI be tracked? 

>
> Only authorities such as authorities, law enforcement and providers
>

Yupsss, IMEI (International Mobile Equipment Identity) can be used to track a lost cell phone: 

1. IMEI is a unique number that every cell phone device has

2. The IMEI number cannot be changed

3. The IMEI remains intact even if the phone runs out of battery, the mobile network is turned off, or the GPS is turned off

To track your phone with IMEI, you can: 

1. Record the phone's IMEI number

2. Report the lost phone to the police and SIM card provider

3. The authorities will do the tracking using the IMEI number 

To find your phone's IMEI number, you can:

1. Type *#06# in your phone's "Call" menu

2. Go to your phone's "Settings" menu and select "About Phone"

3. On you box phone there is a IMEI 

For successful IMEI tracking, make sure your phone is connected to the internet or GPS and is on. Immediately do the tracking after the cell phone is lost so that the chances of tracking it are greater

### How it works

1. The IMEI number is a unique 15-digit code that allows law enforcement to locate a phone by triangulating signals from nearby cell towers
2. Collaboration with mobile network operators e.g (XL, TSEL, IM3). The law enforcers work with mobile network operators to access the network's database and identify the cell tower a device is connected to

### Challenges

1. One challenge is that IMEI numbers can be changed

2. Legal restrictions. Law enforcement usually needs a warrant based on probable cause to track a cell phone

To help the law enforcers recover a stolen phone, you can provide them with the IMEI number and other technical information. You can also take these steps to protect your phone:

1. Use a strong PIN, passcode, password, or pattern

2. Set up a tracking app on your phone

3. Turn off message previews

4. Back up your phone data regularly

5. Set up two-factor authentication codes 

## Can IMEI change?

Idk (I don't know) the details yet, but from several articles I've read, it's possible. But this is illegal, there may be impacts, I haven't studied this in detail

# What is BTS?

A base transceiver station (BTS) or a baseband unit[1] (BBU) is a piece of equipment that facilitates wireless communication between user equipment (UE) and a network. UEs are devices like mobile phones (handsets), WLL phones, computers with wireless Internet connectivity, or antennas mounted on buildings or telecommunication towers. The network can be that of any of the wireless communication technologies like GSM, CDMA, wireless local loop, Wi-Fi, WiMAX or other wide area network (WAN) technology

BTS is also referred to as the node B (in 3G networks) or, simply, the base station (BS). For discussion of the LTE standard the abbreviation eNB for evolved node B is widely used, and GNodeB for 5G

Though the term BTS can be applicable to any of the wireless communication standards, it is generally associated with mobile communication technologies like GSM and CDMA. In this regard, a BTS forms part of the base station subsystem (BSS) developments for system management. It may also have equipment for encrypting and decrypting communications, spectrum filtering tools (band pass filters) and so on. Antennas may also be considered as components of BTS in general sense as they facilitate the functioning of BTS. Typically a BTS will have several transceivers (TRXs) which allow it to serve several different frequencies and different sectors of the cell (in the case of sectorised base stations). A BTS is controlled by a parent base station controller via the base station control function (BCF). The BCF is implemented as a discrete unit or even incorporated in a TRX in compact base stations. The BCF provides an operations and maintenance (O&M) connection to the network management system (NMS), and manages operational states of each TRX, as well as software handling and alarm collection. The basic structure and functions of the BTS remains the same regardless of the wireless technologies

# What is Triangulation

Curiulation in Cell Phone Tracking:

Triangulation is a mathematical technique used to determine the location of an object using information from at least three known reference points. In the context of cell phone tracking, triangulation involves using data from multiple sources, such as cellular signals, GPS, and Wi-Fi, to determine a cell phone's location with fairly high accuracy. Not just anyone can do it because it requires sensitive data such as IMEI, LAC, CID, etc. which are only accepted by the provider/network provider. However, it can still be used by the police because they are the authorities.

Triangulation is so named because conceptually it looks like forming a triangle using three BTS towers that are simultaneously connected to our cellphone

Each BTS tower is divided into three sectors, which we can call the Alpha, Beta and Gamma sectors (α, ß, Y). Each sector is used to measure the distance from the user's location to the BTS tower

# What is MCC & MNC? 

Mobile Country Codes (MCC) and Mobile Network Codes (MNC). Mobile Country Codes (MCC) are used in wireless telephone networks (GSM, CDMA, UMTS, etc.) in order to identify the country which a mobile subscriber belongs to. In order to uniquely identify a mobile subscribers network the MCC is combined with a Mobile Network Code (MNC). The combination of MCC and MNC is called HNI (Home network identity) and is the combination of both in one string (e.g. MCC= 262 and MNC = 01 results in an HNI of 26201). If you combine the HNI with the MSIN (Mobile Subscriber Identification Number) the result is the so called IMSI (integrated mobile subscriber identify). Below you can browse/search the list of countries and their MCCs for free in order to identify any MCC, MNC or HNI of the world

Example MCC & MNC on Indonesian and the provider list 

![image](https://github.com/user-attachments/assets/01c3935e-8cb3-4788-a190-0385524dc7b7)

# What is CDR (Cell Data Record)

Cell Data Record (CDR) or Call Detail Record is a data record that contains information about phone calls or other telecommunication transactions. CDR can be used by cellular service providers for various purposes, such as billing, coverage, and analysis. Here is some of the information recorded in a CDR:

1. Caller's name and phone number

2. Name and phone number of the caller

3. Date and time of the call

4. Duration of the call

5. Call completion status

6. Features was used

7. Call termination reason

8. ID of the cell tower traversed 

CDRs are collected periodically for processing into usage, capacity, performance and diagnostic reports

# What is Cell Towers (Cell Mapper)

CellMapper is an app that can show you the cellular coverage available through a cellular service provider's frequency range. It gives you detailed information about the networks closest to you and even allows you to help by using your own information. You can use apps like NetMonster, SMSping for tester and you can search the location using OpencellID or Cellmapper on this repo 

Example 

![image](https://github.com/user-attachments/assets/ad0121c3-0f56-488d-89f2-80136ddfae8d)

MCC : 510 [Indonesia]

MNC : 10 [PT Telekomunikasi Selullar]

LAC : 5530 [Location Area Code]

CELLID : 36246472 [BTS Unique Identifier]

The LAC CID information can be legally obtained by Law Enforcement through Call Data Record (“CDR”) which is stored by each telecommunication operator for a period of 3 months. Some operators even store CDR for up to 6 months. The Cell ID is usually used as a clue to find out the location of the SMS sender

# Notes
> 
> Tracking phone number not easy, there is law and if you want try you can use NetMonster, SMSping, SDR, Sigploit for simulatioun. I will make changes to the article here and review it and add case study examples
>

# Keyword tips 

VLR, IMSI, MSISDN, MRSN, Signaling, Teclo, VOIP, GSM, MCC, MSIN, SS7, HLR, VOIP, AOL Signal Int (SIGINT) 

# Reffernce 

- [Stingray phone tracker](https://archive.ph/2NO9h)
- [Lawful interception](https://en.wikipedia.org/wiki/Lawful_interception)
- [IMSI CATCHER](https://sls.eff.org/technologies/cell-site-simulators-imsi-catchers)
- [Telkom University](https://openlibrary.telkomuniversity.ac.id/pustaka/91838/perencanaan-jaringan-umts-pada-frekuensi-900-mhz-studi-kasus-area-yogyakarta.html)
- [Wikipedia 4G](https://id.wikipedia.org/wiki/4G#)
- [Forum Seccodeid Trace Cell Phone Num](https://forum.seccodeid.com/d/mencari-dan-melacak-nomor-hp-dengan-teknik-osint)
- [What is BTS](https://en.wikipedia.org/wiki/Base_transceiver_station)
- [cell phone triangulation](https://www.linkedin.com/pulse/cell-phone-triangulation-boney-maundu/)
- [Triangulation Cell Work TegalSec Blog](https://blog.tegalsec.org/methode-melacak-ponsel-triangulating-with-bts-for-swift-recovery/)
- [Rifky the Cyber CH](https://www.youtube.com/@RifkyTheCyber) 
- [mcc and mnc](https://www.mcc-mnc.com/)
- [ss7](https://www.slideshare.net/HandhikaYP/signaling-system-7-ss7-telekomunikasi)
- [How can I find a Google account by phone number?](https://www.aware-online.com/en/how-can-i-find-a-google-account-by-phone-number/)
- [SNIFING GSM IMSI CATCHER](https://medium.com/@boluksadettin_77351/sniffing-gsm-data-with-simple-imsi-catcher-and-gr-gsm-d5d23ffdebcf)
- [osmocom](https://osmocom.org/projects)
- [QCSUPER: A tool for capturing your 2G/3G/4G air traffic on QUALCOMM-based phones](https://forum.seccodeid.com/d/presenting-qcsuper-a-tool-for-capturing-your-2g-3g-4g-air-traffic-on-qualcomm-based-phones)
- [GPRS & GGSN](https://en.wikipedia.org/wiki/GPRS_core_network)
- [Signalling based trace activation from SGSN towards GGSN](https://patents.google.com/patent/EP2051548A1/en)
- [GSM Arch Network](https://mobilepacketcore.com/gprs-network-architecture/)
- [OsmoGGSN](https://ftp.osmocom.org/docs/osmo-ggsn/master/osmoggsn-vty-reference.pdf)
- [OsmocomGGSN User Manual](https://ftp.osmocom.org/docs/osmo-ggsn/master/osmoggsn-usermanual.pdf)
- [SPECTRAL-GSM: A Web-Based GSM Interception Platform Built on OsmocomBB
](https://www.rtl-sdr.com/spectral-gsm-a-web-based-gsm-interception-platform-built-on-osmocombb/)