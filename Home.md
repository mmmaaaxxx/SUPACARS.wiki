Welcome to the SUPACARS wiki!
# SUPACARS

ACARS is an acronym for Aircraft Communications Addressing and Reporting System. It is a digital datalink system that enables the transmission of short messages between aircraft and ground stations via airband radio or satellite. The protocol was designed by Aeronautical Radio Incorporated (ARINC) and first deployed in 1976 in the USA to reduce crew workload. This version of ACARS receiver has been developed in the context of our final year project at ISAE-SUPAERO. The main goal of the project was to demonstrate the feasibility and simplicity of implementation of this kind of receiver thanks to SDR technology.

## How to install GNU Radio

GNU Radio is a free software development toolkit that provides the signal processing runtime and processing blocks to implement software radios using readily-available, low-cost external RF hardware and commodity processors. It is widely used in hobbyist, academic and commercial environments to support wireless communications research as well as to implement real-world radio systems.

We recommend to install GNU Radio from source instead of from distribution repositories (http://gnuradio.org/redmine/projects/gnuradio/wiki/InstallingGRFromSource).

## How to install ACARSdecoder and ACARSparser blocks

Before installing the two SUPACARS blocks we recommend to install the following python package as root:
<pre>
$ apt-get install python-pil.imagetk
$ apt-get install python-pip 
$ pip install wget
$ pip install beautifulsoup4
$ pip install requests
</pre>

To install these blocks move to .../gr-supacars/build folder and follow the command below.

<pre>
$ rm *
$ cmake ../
$ make 
$ sudo make install
</pre>

### ACARSdecoder 

This blocks requires an oversampled base-band input signal. We remind you that the channel of interest is a 5 KHz channel centered on the 131.725 MHz carrier (Europe Primary). We recommend to oversample the signal by a factor 10 that is to say at 48 kHz. The role of this block is to perform acars frames decoding (sample synchronization, parity check control, bits to character conversion, ...). The output parameters of the block are the sampling frequency and the correlation threshold used to detect the beginning of the ACARS frames. This last parameter can be adjusted in real time by the user in the GUI. You can find more theoretical details about the decoder architecture in the enclosed report/article.

### ACARSparser

This block is supposed to receive asynchronous messages from the ACARSdecoder output. Its role is to parse information contained in the ACARS frame to make it understandable for humans.The two input parameters of this block are the request mode and the IATA API Key. If the request mode is set to "True" then the parser will perform some HTTP and JSON requests to get extra information about the plane. Concerning the second parameter, if you want to exploit the IATA database in the request mode, you can put there your own API Key. The architecture of the parser is based on the ARINC 618/620 standard.

## An example of receiver implementation with the ACARSDecoder and the ACARSParser blocks

![GNU Radio architecture overview](https://sourceforge.isae.fr/attachments/download/2340/supacars-architecture.png)


The *UHD USRP Source* block allows the configuration of the SDR receiver with the following parameters :
 - central frequency  = 131,215 MHz
 - sampling frequency = 500 KHz

The *Low Pass Filter* block with a cut-off frequency of 5 KHz allows to retrieve only the band of interest. A resampling of the signal at the frequency of 48 KHz is computed by the *Polyphase Arbitrary Resampler* block, then an amplitude demodulation is done by the *ComplexToMag* and *DC Blocker* blocks. The *ACARSDecoder* block allows the acars frame synchronisation and  decoding whereas the *ACARSParser* block interprets each frame asynchronously.
The other blocks are here to display the information of interest for the user in the GUI. For instance, the *PyQT Text Outputs*  display two consoles with the raw format and the interpreted format of the decoded frames. The *QT GUI  Time Sink* shows in real time the received signal after the amplitude demodulation.

The PyQT blocks are available through git : https://github.com/osh/gr-pyqt.git. After downloading the source, you must follow the commands below.

<pre>
$ cd gr-pyqt
$ mkdir build
$ cd build
$ cmake ../
$ make 
$ sudo make install
</pre>

## Git repository

<pre>
git clone https://sourceforge.isae.fr/git/supacars
</pre>

## Licence

SUPACARS is governed by the CeCILL license (GPL compatible) abiding by the rules of distribution of free software.
You can have more information about CeCILL licence on the Free Software Foundation website http://www.gnu.org/licenses/license-list.html.
You can use , modify and or redistribute this software according to the CeCILL licence as published by CEA, CNRS and Inria on the site http://www.cecill.info.