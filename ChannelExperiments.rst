-------------------
Channel Experiments
-------------------
:Authors:
    Sebastiano Rusca <sebastiano.rusca@gmail.com>

.. contents:: Table of Contents

Introduction
++++++++++++
Various experiment to test performance, acquire use experience and test workflow possibility were run with *FullSWOF_2D-v.1.07.00* in different two levels channels with standard cross-section. The utilities used to manipulate the channel and interact with *FullSWOF_2D* are contained in the *GNU Octave package* fswof2d_

.. _fswof2d: https://bitbucket.org/binello7/fswof2d

Channel Description
++++++++++++++++++++++
The cross-section of the symmetrical two levels channel, composed of outer embankments, floodplains, river banks and river bed was generated using the ``csec_channel2lvlsym`` function of the aforementioned package. The cross-section was then extruded with ``extrude_csec`` along the y-axis in order to generate a full 3D-topography with horizontal straight longitudinal axis. This base topography could then be further manipulated in order to obtain specific slopes and shapes.

  

.. figure:: img/channel.png
   :scale: 40 % 
   :align: center
   :alt: channel set-up
   
   Channel set-up and properties

============  ================== ============== ==================================================
Figure        Function Parameter Default value  Description
============  ================== ============== ==================================================
Er, El        Embankment         10             embankments projection length
Pr, Pl        Plain              40             floodplains width
rb, lb        RiverBank          5              river banks projection length
B             RiverBed           30             river bed width
H1            BankHeight         3              channel banks height
H2            EmbankmentHeight   10             outer embankments height
============  ================== ============== ==================================================

dx            XSpacing            [m]           spacing between X-sections (longitudinal)
dy            YSpacing            [m]           spacing in y-direction (lateral)    
B             RiverBed            [m]           river bed width
rb            RightBank           [m]           channel bank projection length (right)
lb            LeftBank            [m]           channel bank projection length (left)
Pr            RightPlain          [m]           width floodplain right
Pl            LeftPlain           [m]           width floodplain left 
Er            RightEmbankment     [m]           embankment projection length (right)
El            LeftEmbankment      [m]           embankment projection length (left)
H1            ChannelHeight       [m]           channel height
H2            EmbankmentsHeight   [m]           embankment height
z\ :sub:`0`\  InitialElevation    [m a.s.l.]    initial altitude
J             ChannelSlope        [-]           slope of the channel
L             ChannelLength       [m]           length of the channel