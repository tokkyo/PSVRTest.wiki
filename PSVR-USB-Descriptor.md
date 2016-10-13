
# USB Prober

```
High Speed device @ 7 (0x14200000): .............................................   Composite device: "PlayStation®VR"
    Port Information:   0x101a
           Not Captive
           Attached to Root Hub
           External Device
           Connected
           Enabled
           Connected to External Port
    Number Of Endpoints (includes EP0):   
        Total Endpoints for Configuration 1 (current):   11
    Device Descriptor   
        Descriptor Version Number:   0x0200
        Device Class:   0   (Composite)
        Device Subclass:   0
        Device Protocol:   0
        Device MaxPacketSize:   64
        Device VendorID/ProductID:   0x054C/0x09AF   (Sony Corporation)
        Device Version Number:   0x0107
        Number of Configurations:   1
        Manufacturer String:   1 "Sony Computer Entertainment Inc."
        Product String:   2 "PlayStation®VR"
        Serial Number String:   0 (none)
    Configuration Descriptor (current config)   
        Length (and contents):   383
            Raw Descriptor (hex)    0000: 09 02 7F 01 09 01 00 C0  01 09 04 00 00 00 FF 00  
            Raw Descriptor (hex)    0010: 00 03 09 04 00 01 01 FF  00 00 03 07 05 01 05 00  
            Raw Descriptor (hex)    0020: 04 01 09 04 01 00 00 01  01 00 04 0A 24 01 00 01  
            Raw Descriptor (hex)    0030: 4A 00 02 02 03 0C 24 02  01 01 02 00 01 00 00 00  
            Raw Descriptor (hex)    0040: 00 09 24 06 05 01 01 03  00 00 09 24 03 03 01 01  
            Raw Descriptor (hex)    0050: 00 05 00 0C 24 02 02 01  01 00 02 03 00 00 00 0D  
            Raw Descriptor (hex)    0060: 24 06 06 02 02 01 00 02  00 02 00 00 09 24 03 04  
            Raw Descriptor (hex)    0070: 01 03 00 06 00 09 04 02  00 00 01 02 00 05 09 04  
            Raw Descriptor (hex)    0080: 02 01 01 01 02 00 05 07  24 01 03 00 01 00 0B 24  
            Raw Descriptor (hex)    0090: 02 01 01 02 10 01 80 BB  00 09 05 82 05 C0 00 04  
            Raw Descriptor (hex)    00a0: 00 00 07 25 01 80 00 00  00 09 04 03 00 00 01 02  
            Raw Descriptor (hex)    00b0: 00 06 09 04 03 01 01 01  02 00 06 07 24 01 02 00  
            Raw Descriptor (hex)    00c0: 01 00 0B 24 02 01 02 02  10 01 80 BB 00 09 05 02  
            Raw Descriptor (hex)    00d0: 05 C0 00 04 00 00 07 25  01 80 00 00 00 09 04 04  
            Raw Descriptor (hex)    00e0: 00 01 03 00 00 07 09 21  11 01 00 01 22 15 00 07  
            Raw Descriptor (hex)    00f0: 05 83 03 40 00 03 09 04  05 00 02 03 00 00 08 09  
            Raw Descriptor (hex)    0100: 21 11 01 00 01 22 17 00  07 05 84 03 40 00 04 07  
            Raw Descriptor (hex)    0110: 05 04 03 40 00 04 09 04  06 00 00 FF 00 00 09 09  
            Raw Descriptor (hex)    0120: 04 06 01 01 FF 00 00 09  07 05 05 05 00 04 03 09  
            Raw Descriptor (hex)    0130: 04 06 02 01 FF 00 00 00  07 05 05 05 00 04 02 09  
            Raw Descriptor (hex)    0140: 04 06 03 01 FF 00 00 00  07 05 05 05 00 04 01 09  
            Raw Descriptor (hex)    0150: 04 07 00 01 FF 01 00 0A  07 05 87 02 00 02 00 09  
            Raw Descriptor (hex)    0160: 04 08 00 02 03 00 00 0B  09 21 11 01 00 01 22 9F  
            Raw Descriptor (hex)    0170: 00 07 05 86 03 40 00 04  07 05 06 03 40 00 04 
        Number of Interfaces:   9
        Configuration Value:   1
        Attributes:   0xC0 (self-powered)
        MaxPower:   2 mA
        Interface #0 - Vendor-specific ..............................................   "PS VR 3D Audio"
            Alternate Setting   0
            Number of Endpoints   0
            Interface Class:   255   (Vendor-specific)
            Interface Subclass;   0   (Vendor-specific)
            Interface Protocol:   0
        Interface #0 - Vendor-specific (#1) ..............................................   "PS VR 3D Audio"
            Alternate Setting   1
            Number of Endpoints   1
            Interface Class:   255   (Vendor-specific)
            Interface Subclass;   0   (Vendor-specific)
            Interface Protocol:   0
            Endpoint 0x01 - Isochronous Output   
                Address:   0x01  (OUT)
                Attributes:   0x05  (Isochronous asynchronous data endpoint)
                Max Packet Size:   0x0400  (1024 x 1  transactions opportunities per microframe)
                Polling Interval:   1 (1 microframe (125 microsecs) )
        Interface #1 - Audio/Control ..............................................   "PS VR Audio"
            Alternate Setting   0
            Number of Endpoints   0
            Interface Class:   1   (Audio)
            Interface Subclass;   1   (Control)
            Interface Protocol:   0
            Audio Control Class Specific Header   
                Descriptor Version Number:   01.00
                Class Specific Size:   74
                Number of Audio Interfaces:   2
                Audio Interface Number:   2
                Audio Interface Number:   3
                Dump Contents (hex):   0A 24 01 00 01 4A 00 02 02 03 
            Audio Class Specific Input Terminal   
                Terminal ID:   1
                Input Terminal Type:   0x201 (Microphone)
                OutTerminal ID:   0 [NONE]
                Number of Channels:   1
                Spatial config of channels:   0000000000000000
                String index for first logical channel:   0
                Terminal Name String Index:   0 [NONE]
            Audio Class Specific Feature   
                Unit ID:   5
                Source ID:   1
                Control Size:   1
                Number of Channels (ch):   1
                    Master Channel:......................... ( Volume, Mute )
                    Left Front:............................. (  )
                Feature Unit Name String Index:   0
                Dump Contents (hex):   09 24 06 05 01 01 03 00 00 
            Audio Class Specific Output Terminal   
                Terminal ID:   3
                Output Terminal Type:   0x101 (USB Isochronous Stream)
                InTerminal ID:   0 [NONE]
                Source ID:   5
                Terminal Name String Index:   0 [NONE]
            Audio Class Specific Input Terminal   
                Terminal ID:   2
                Input Terminal Type:   0x101 (USB streaming)
                OutTerminal ID:   0 [NONE]
                Number of Channels:   2
                Spatial config of channels:   0000000000000011
                                  ^.  Left Front
                                 ^..  Right Front
                String index for first logical channel:   0
                Terminal Name String Index:   0 [NONE]
            Audio Class Specific Feature   
                Unit ID:   6
                Source ID:   2
                Control Size:   2
                Number of Channels (ch):   2
                    Master Channel:......................... ( Mute )
                    Left Front:............................. ( Volume )
                    Right Front:............................ ( Volume )
                Feature Unit Name String Index:   0
                Dump Contents (hex):   0D 24 06 06 02 02 01 00 02 00 02 00 00 
            Audio Class Specific Output Terminal   
                Terminal ID:   4
                Output Terminal Type:   0x301 (Speaker)
                InTerminal ID:   0 [NONE]
                Source ID:   6
                Terminal Name String Index:   0 [NONE]
        Interface #2 - Audio/Streaming ..............................................   "PS VR Audio Mic"
            Alternate Setting   0
            Number of Endpoints   0
            Interface Class:   1   (Audio)
            Interface Subclass;   2   (Streaming)
            Interface Protocol:   0
        Interface #2 - Audio/Streaming (#1) ..............................................   "PS VR Audio Mic"
            Alternate Setting   1
            Number of Endpoints   1
            Interface Class:   1   (Audio)
            Interface Subclass;   2   (Streaming)
            Interface Protocol:   0
            Audio Control Class Specific Header   
                Audio Stream General   
                    Endpoint Terminal ID:   3
                    Delay:   0 frames     (Delay NOT SUPPORTED)
                    Format Tag:   0x0001 (PCM)
            Audio Class Specific Audio Data Format   
                Audio Stream Format Type Desc.   
                    Format Type:   1 PCM
                    Number Of Channels:   1 MONO
                    Sub Frame Size:   2
                    Bit Resolution:   16
                    Sample Frequency Type:   0x01 (Discrete)
                    Sample Frequency:   48000 Hz
            Endpoint 0x82 - Isochronous Input   
                Address:   0x82  (IN)
                Attributes:   0x05  (Isochronous asynchronous data endpoint)
                Max Packet Size:   0x00c0  (192 x 1  transactions opportunities per microframe)
                Polling Interval:   4 (8 microframes (1 msecs) )
            Class-Specific AS Audio EndPoint   
                Attributes:   0x80    MaxPacketsOnly
                bLockDelayUnits:   0x00  (UNDEFINED)
                wLockDelay:   0 
        Interface #3 - Audio/Streaming ..............................................   "PS VR Audio Chat"
            Alternate Setting   0
            Number of Endpoints   0
            Interface Class:   1   (Audio)
            Interface Subclass;   2   (Streaming)
            Interface Protocol:   0
        Interface #3 - Audio/Streaming (#1) ..............................................   "PS VR Audio Chat"
            Alternate Setting   1
            Number of Endpoints   1
            Interface Class:   1   (Audio)
            Interface Subclass;   2   (Streaming)
            Interface Protocol:   0
            Audio Control Class Specific Header   
                Audio Stream General   
                    Endpoint Terminal ID:   2
                    Delay:   0 frames     (Delay NOT SUPPORTED)
                    Format Tag:   0x0001 (PCM)
            Audio Class Specific Audio Data Format   
                Audio Stream Format Type Desc.   
                    Format Type:   1 PCM
                    Number Of Channels:   2 STEREO
                    Sub Frame Size:   2
                    Bit Resolution:   16
                    Sample Frequency Type:   0x01 (Discrete)
                    Sample Frequency:   48000 Hz
            Endpoint 0x02 - Isochronous Output   
                Address:   0x02  (OUT)
                Attributes:   0x05  (Isochronous asynchronous data endpoint)
                Max Packet Size:   0x00c0  (192 x 1  transactions opportunities per microframe)
                Polling Interval:   4 (8 microframes (1 msecs) )
            Class-Specific AS Audio EndPoint   
                Attributes:   0x80    MaxPacketsOnly
                bLockDelayUnits:   0x00  (UNDEFINED)
                wLockDelay:   0 
        Interface #4 - HID ..............................................   "PS VR Sensor"
            Alternate Setting   0
            Number of Endpoints   1
            Interface Class:   3   (HID)
            Interface Subclass;   0
            Interface Protocol:   0
            HID Descriptor   
                Descriptor Version Number:   0x0111
                Country Code:   0
                Descriptor Count:   1
                Descriptor 1   
                    Type:   0x22  (Report Descriptor)
                    Length (and contents):   21
                        Raw Descriptor (hex)    0000: 06 01 FF 09 01 A1 01 09  10 15 00 26 FF 00 75 08  
                        Raw Descriptor (hex)    0010: 95 40 81 02 C0 
                    Parsed Report Descriptor:   
                          Usage Page    (Vendor defined 1) 
                          Usage 1 (0x1)    
                              Collection (Application)    
                                Usage 16 (0x10)    
                                Logical Minimum.........    (0)  
                                Logical Maximum.........    (255)  
                                Report Size.............    (8)  
                                Report Count............    (64)  
                                Input...................   (Data, Variable, Absolute, No Wrap, Linear, Preferred State, No Null Position, Bitfield) 
                              End Collection     
            Endpoint 0x83 - Interrupt Input   
                Address:   0x83  (IN)
                Attributes:   0x03  (Interrupt)
                Max Packet Size:   0x0040  (64 x 1  transactions opportunities per microframe)
                Polling Interval:   3 (4 microframes (375 microsecs) )
        Interface #5 - HID ..............................................   "PS VR Control"
            Alternate Setting   0
            Number of Endpoints   2
            Interface Class:   3   (HID)
            Interface Subclass;   0
            Interface Protocol:   0
            HID Descriptor   
                Descriptor Version Number:   0x0111
                Country Code:   0
                Descriptor Count:   1
                Descriptor 1   
                    Type:   0x22  (Report Descriptor)
                    Length (and contents):   23
                        Raw Descriptor (hex)    0000: 06 00 FF 15 00 26 FF 00  09 08 A1 01 09 80 85 40  
                        Raw Descriptor (hex)    0010: 75 08 95 04 B1 02 C0 
                    Parsed Report Descriptor:   
                          Usage Page    (Vendor defined 0) 
                          Logical Minimum.........    (0)  
                          Logical Maximum.........    (255)  
                          Usage 8 (0x8)    
                              Collection (Application)    
                                Usage 128 (0x80)    
                                ReportID................    (64)  
                                Report Size.............    (8)  
                                Report Count............    (4)  
                                Feature.................   (Data, Variable, Absolute, No Wrap, Linear, Preferred State, No Null Position, Nonvolatile, Bitfield) 
                              End Collection     
            Endpoint 0x84 - Interrupt Input   
                Address:   0x84  (IN)
                Attributes:   0x03  (Interrupt)
                Max Packet Size:   0x0040  (64 x 1  transactions opportunities per microframe)
                Polling Interval:   4 (8 microframes (1 msecs) )
            Endpoint 0x04 - Interrupt Output   
                Address:   0x04  (OUT)
                Attributes:   0x03  (Interrupt)
                Max Packet Size:   0x0040  (64 x 1  transactions opportunities per microframe)
                Polling Interval:   4 (8 microframes (1 msecs) )
        Interface #6 - Vendor-specific ..............................................   "PS VR H.264"
            Alternate Setting   0
            Number of Endpoints   0
            Interface Class:   255   (Vendor-specific)
            Interface Subclass;   0   (Vendor-specific)
            Interface Protocol:   0
        Interface #6 - Vendor-specific (#1) ..............................................   "PS VR H.264"
            Alternate Setting   1
            Number of Endpoints   1
            Interface Class:   255   (Vendor-specific)
            Interface Subclass;   0   (Vendor-specific)
            Interface Protocol:   0
            Endpoint 0x05 - Isochronous Output   
                Address:   0x05  (OUT)
                Attributes:   0x05  (Isochronous asynchronous data endpoint)
                Max Packet Size:   0x0400  (1024 x 1  transactions opportunities per microframe)
                Polling Interval:   3 (4 microframes (375 microsecs) )
        Interface #6 - Vendor-specific (#2)   
            Alternate Setting   2
            Number of Endpoints   1
            Interface Class:   255   (Vendor-specific)
            Interface Subclass;   0   (Vendor-specific)
            Interface Protocol:   0
            Endpoint 0x05 - Isochronous Output   
                Address:   0x05  (OUT)
                Attributes:   0x05  (Isochronous asynchronous data endpoint)
                Max Packet Size:   0x0400  (1024 x 1  transactions opportunities per microframe)
                Polling Interval:   2 (2 microframes (250 microsecs) )
        Interface #6 - Vendor-specific (#3)   
            Alternate Setting   3
            Number of Endpoints   1
            Interface Class:   255   (Vendor-specific)
            Interface Subclass;   0   (Vendor-specific)
            Interface Protocol:   0
            Endpoint 0x05 - Isochronous Output   
                Address:   0x05  (OUT)
                Attributes:   0x05  (Isochronous asynchronous data endpoint)
                Max Packet Size:   0x0400  (1024 x 1  transactions opportunities per microframe)
                Polling Interval:   1 (1 microframe (125 microsecs) )
        Interface #7 - Vendor-specific ..............................................   "PS VR BulkIn"
            Alternate Setting   0
            Number of Endpoints   1
            Interface Class:   255   (Vendor-specific)
            Interface Subclass;   1   (Vendor-specific)
            Interface Protocol:   0
            Endpoint 0x87 - Bulk Input   
                Address:   0x87  (IN)
                Attributes:   0x02  (Bulk)
                Max Packet Size:   512
                Polling Interval:   0 ( Endpoint never NAKs)
        Interface #8 - HID ..............................................   "PS VR Control2"
            Alternate Setting   0
            Number of Endpoints   2
            Interface Class:   3   (HID)
            Interface Subclass;   0
            Interface Protocol:   0
            HID Descriptor   
                Descriptor Version Number:   0x0111
                Country Code:   0
                Descriptor Count:   1
                Descriptor 1   
                    Type:   0x22  (Report Descriptor)
                    Length (and contents):   159
                        Raw Descriptor (hex)    0000: 06 F0 FF 15 00 26 FF 00  75 08 95 3F 09 01 A1 01  
                        Raw Descriptor (hex)    0010: 85 D0 09 D0 B1 02 85 D1  09 D1 B1 02 85 D2 09 D2  
                        Raw Descriptor (hex)    0020: B1 02 85 D3 09 D3 B1 02  C0 09 02 A1 01 85 E0 09  
                        Raw Descriptor (hex)    0030: E0 B1 02 85 E1 09 E1 B1  02 85 E2 09 E2 B1 02 85  
                        Raw Descriptor (hex)    0040: E3 09 E3 B1 02 85 E4 09  E4 B1 02 85 E5 09 E5 B1  
                        Raw Descriptor (hex)    0050: 02 85 E6 09 E6 B1 02 85  E7 09 E7 B1 02 85 E8 09  
                        Raw Descriptor (hex)    0060: E8 B1 02 85 E9 09 E9 B1  02 85 EF 09 EF 95 04 B1  
                        Raw Descriptor (hex)    0070: 02 C0 09 40 A1 01 85 F0  09 47 15 00 26 FF 00 75  
                        Raw Descriptor (hex)    0080: 08 95 3F B1 02 85 F1 09  48 95 3F B1 02 85 F2 09  
                        Raw Descriptor (hex)    0090: 49 95 0F B1 02 85 F3 0A  01 47 95 07 B1 02 C0 
                    Parsed Report Descriptor:   
                          Usage Page    (Vendor defined 240) 
                          Logical Minimum.........    (0)  
                          Logical Maximum.........    (255)  
                          Report Size.............    (8)  
                          Report Count............    (63)  
                          Usage 1 (0x1)    
                              Collection (Application)    
                                ReportID................    (208)  
                                Usage 208 (0xd0)    
                                Feature.................   (Data, Variable, Absolute, No Wrap, Linear, Preferred State, No Null Position, Nonvolatile, Bitfield) 
                                ReportID................    (209)  
                                Usage 209 (0xd1)    
                                Feature.................   (Data, Variable, Absolute, No Wrap, Linear, Preferred State, No Null Position, Nonvolatile, Bitfield) 
                                ReportID................    (210)  
                                Usage 210 (0xd2)    
                                Feature.................   (Data, Variable, Absolute, No Wrap, Linear, Preferred State, No Null Position, Nonvolatile, Bitfield) 
                                ReportID................    (211)  
                                Usage 211 (0xd3)    
                                Feature.................   (Data, Variable, Absolute, No Wrap, Linear, Preferred State, No Null Position, Nonvolatile, Bitfield) 
                              End Collection     
                          Usage 2 (0x2)    
                              Collection (Application)    
                                ReportID................    (224)  
                                Usage 224 (0xe0)    
                                Feature.................   (Data, Variable, Absolute, No Wrap, Linear, Preferred State, No Null Position, Nonvolatile, Bitfield) 
                                ReportID................    (225)  
                                Usage 225 (0xe1)    
                                Feature.................   (Data, Variable, Absolute, No Wrap, Linear, Preferred State, No Null Position, Nonvolatile, Bitfield) 
                                ReportID................    (226)  
                                Usage 226 (0xe2)    
                                Feature.................   (Data, Variable, Absolute, No Wrap, Linear, Preferred State, No Null Position, Nonvolatile, Bitfield) 
                                ReportID................    (227)  
                                Usage 227 (0xe3)    
                                Feature.................   (Data, Variable, Absolute, No Wrap, Linear, Preferred State, No Null Position, Nonvolatile, Bitfield) 
                                ReportID................    (228)  
                                Usage 228 (0xe4)    
                                Feature.................   (Data, Variable, Absolute, No Wrap, Linear, Preferred State, No Null Position, Nonvolatile, Bitfield) 
                                ReportID................    (229)  
                                Usage 229 (0xe5)    
                                Feature.................   (Data, Variable, Absolute, No Wrap, Linear, Preferred State, No Null Position, Nonvolatile, Bitfield) 
                                ReportID................    (230)  
                                Usage 230 (0xe6)    
                                Feature.................   (Data, Variable, Absolute, No Wrap, Linear, Preferred State, No Null Position, Nonvolatile, Bitfield) 
                                ReportID................    (231)  
                                Usage 231 (0xe7)    
                                Feature.................   (Data, Variable, Absolute, No Wrap, Linear, Preferred State, No Null Position, Nonvolatile, Bitfield) 
                                ReportID................    (232)  
                                Usage 232 (0xe8)    
                                Feature.................   (Data, Variable, Absolute, No Wrap, Linear, Preferred State, No Null Position, Nonvolatile, Bitfield) 
                                ReportID................    (233)  
                                Usage 233 (0xe9)    
                                Feature.................   (Data, Variable, Absolute, No Wrap, Linear, Preferred State, No Null Position, Nonvolatile, Bitfield) 
                                ReportID................    (239)  
                                Usage 239 (0xef)    
                                Report Count............    (4)  
                                Feature.................   (Data, Variable, Absolute, No Wrap, Linear, Preferred State, No Null Position, Nonvolatile, Bitfield) 
                              End Collection     
                          Usage 64 (0x40)    
                              Collection (Application)    
                                ReportID................    (240)  
                                Usage 71 (0x47)    
                                Logical Minimum.........    (0)  
                                Logical Maximum.........    (255)  
                                Report Size.............    (8)  
                                Report Count............    (63)  
                                Feature.................   (Data, Variable, Absolute, No Wrap, Linear, Preferred State, No Null Position, Nonvolatile, Bitfield) 
                                ReportID................    (241)  
                                Usage 72 (0x48)    
                                Report Count............    (63)  
                                Feature.................   (Data, Variable, Absolute, No Wrap, Linear, Preferred State, No Null Position, Nonvolatile, Bitfield) 
                                ReportID................    (242)  
                                Usage 73 (0x49)    
                                Report Count............    (15)  
                                Feature.................   (Data, Variable, Absolute, No Wrap, Linear, Preferred State, No Null Position, Nonvolatile, Bitfield) 
                                ReportID................    (243)  
                                Usage 18177 (0x4701)    
                                Report Count............    (7)  
                                Feature.................   (Data, Variable, Absolute, No Wrap, Linear, Preferred State, No Null Position, Nonvolatile, Bitfield) 
                              End Collection     
            Endpoint 0x86 - Interrupt Input   
                Address:   0x86  (IN)
                Attributes:   0x03  (Interrupt)
                Max Packet Size:   0x0040  (64 x 1  transactions opportunities per microframe)
                Polling Interval:   4 (8 microframes (1 msecs) )
            Endpoint 0x06 - Interrupt Output   
                Address:   0x06  (OUT)
                Attributes:   0x03  (Interrupt)
                Max Packet Size:   0x0040  (64 x 1  transactions opportunities per microframe)
                Polling Interval:   4 (8 microframes (1 msecs) )
    Device Qualifier Descriptor   
        Descriptor Version Number:   0x0200
        Device Class   0   (Composite)
        Device Subclass   0
        Device Protocol   0
        Device MaxPacketSize:   64
        Number of Configurations:   1
        bReserved:   0
    Other Speed Configuration Descriptor   
        Length (and contents):   351
            Raw Descriptor (hex)    0000: 09 07 5F 01 09 01 00 C0  01 09 04 00 00 00 FF 00  
            Raw Descriptor (hex)    0010: 00 03 09 04 00 01 01 FF  00 00 03 07 05 01 05 FF  
            Raw Descriptor (hex)    0020: 03 01 09 04 01 00 00 01  01 00 04 0A 24 01 00 01  
            Raw Descriptor (hex)    0030: 4A 00 02 02 03 0C 24 02  01 01 02 00 01 00 00 00  
            Raw Descriptor (hex)    0040: 00 09 24 06 05 01 01 03  00 00 09 24 03 03 01 01  
            Raw Descriptor (hex)    0050: 00 05 00 0C 24 02 02 01  01 00 02 03 00 00 00 0D  
            Raw Descriptor (hex)    0060: 24 06 06 02 02 01 00 02  00 02 00 00 09 24 03 04  
            Raw Descriptor (hex)    0070: 01 03 00 06 00 09 04 02  00 00 01 02 00 05 09 04  
            Raw Descriptor (hex)    0080: 02 01 01 01 02 00 05 07  24 01 03 00 01 00 0B 24  
            Raw Descriptor (hex)    0090: 02 01 01 02 10 01 80 BB  00 09 05 82 05 C0 00 01  
            Raw Descriptor (hex)    00a0: 00 00 07 25 01 80 00 00  00 09 04 03 00 00 01 02  
            Raw Descriptor (hex)    00b0: 00 06 09 04 03 01 01 01  02 00 06 07 24 01 02 00  
            Raw Descriptor (hex)    00c0: 01 00 0B 24 02 01 02 02  10 01 80 BB 00 09 05 02  
            Raw Descriptor (hex)    00d0: 05 40 00 01 00 00 07 25  01 80 00 00 00 09 04 04  
            Raw Descriptor (hex)    00e0: 00 01 03 00 00 07 09 21  11 01 00 01 22 15 00 07  
            Raw Descriptor (hex)    00f0: 05 83 03 40 00 01 09 04  05 00 02 03 00 00 08 09  
            Raw Descriptor (hex)    0100: 21 11 01 00 01 22 17 00  07 05 84 03 40 00 01 07  
            Raw Descriptor (hex)    0110: 05 04 03 40 00 01 09 04  06 00 00 FF 00 00 09 09  
            Raw Descriptor (hex)    0120: 04 06 01 01 FF 00 00 09  07 05 05 05 FF 03 01 09  
            Raw Descriptor (hex)    0130: 04 07 00 01 FF 01 00 0A  07 05 87 02 40 00 00 09  
            Raw Descriptor (hex)    0140: 04 08 00 02 03 00 00 0B  09 21 11 01 00 01 22 9F  
            Raw Descriptor (hex)    0150: 00 07 05 86 03 40 00 01  07 05 06 03 40 00 01 
        Number of Interfaces:   9
        Configuration Value:   1
        Attributes:   0xC0 (self-powered)
        MaxPower:   2 mA
        Interface #0 - Vendor-specific ..............................................   "PS VR 3D Audio"
            Alternate Setting   0
            Number of Endpoints   0
            Interface Class:   255   (Vendor-specific)
            Interface Subclass;   0   (Vendor-specific)
            Interface Protocol:   0
        Interface #0 - Vendor-specific (#1) ..............................................   "PS VR 3D Audio"
            Alternate Setting   1
            Number of Endpoints   1
            Interface Class:   255   (Vendor-specific)
            Interface Subclass;   0   (Vendor-specific)
            Interface Protocol:   0
            Endpoint 0x01 - Isochronous Output   
                Address:   0x01  (OUT)
                Attributes:   0x05  (Isochronous asynchronous data endpoint)
                Max Packet Size:   1023
                Polling Interval:   1 ms
        Interface #1 - Audio/Control ..............................................   "PS VR Audio"
            Alternate Setting   0
            Number of Endpoints   0
            Interface Class:   1   (Audio)
            Interface Subclass;   1   (Control)
            Interface Protocol:   0
            Audio Control Class Specific Header   
                Descriptor Version Number:   01.00
                Class Specific Size:   74
                Number of Audio Interfaces:   2
                Audio Interface Number:   2
                Audio Interface Number:   3
                Dump Contents (hex):   0A 24 01 00 01 4A 00 02 02 03 
            Audio Class Specific Input Terminal   
                Terminal ID:   1
                Input Terminal Type:   0x201 (Microphone)
                OutTerminal ID:   0 [NONE]
                Number of Channels:   1
                Spatial config of channels:   0000000000000000
                String index for first logical channel:   0
                Terminal Name String Index:   0 [NONE]
            Audio Class Specific Feature   
                Unit ID:   5
                Source ID:   1
                Control Size:   1
                Number of Channels (ch):   1
                    Master Channel:......................... ( Volume, Mute )
                    Left Front:............................. (  )
                Feature Unit Name String Index:   0
                Dump Contents (hex):   09 24 06 05 01 01 03 00 00 
            Audio Class Specific Output Terminal   
                Terminal ID:   3
                Output Terminal Type:   0x101 (USB Isochronous Stream)
                InTerminal ID:   0 [NONE]
                Source ID:   5
                Terminal Name String Index:   0 [NONE]
            Audio Class Specific Input Terminal   
                Terminal ID:   2
                Input Terminal Type:   0x101 (USB streaming)
                OutTerminal ID:   0 [NONE]
                Number of Channels:   2
                Spatial config of channels:   0000000000000011
                                  ^.  Left Front
                                 ^..  Right Front
                String index for first logical channel:   0
                Terminal Name String Index:   0 [NONE]
            Audio Class Specific Feature   
                Unit ID:   6
                Source ID:   2
                Control Size:   2
                Number of Channels (ch):   2
                    Master Channel:......................... ( Mute )
                    Left Front:............................. ( Volume )
                    Right Front:............................ ( Volume )
                Feature Unit Name String Index:   0
                Dump Contents (hex):   0D 24 06 06 02 02 01 00 02 00 02 00 00 
            Audio Class Specific Output Terminal   
                Terminal ID:   4
                Output Terminal Type:   0x301 (Speaker)
                InTerminal ID:   0 [NONE]
                Source ID:   6
                Terminal Name String Index:   0 [NONE]
        Interface #2 - Audio/Streaming ..............................................   "PS VR Audio Mic"
            Alternate Setting   0
            Number of Endpoints   0
            Interface Class:   1   (Audio)
            Interface Subclass;   2   (Streaming)
            Interface Protocol:   0
        Interface #2 - Audio/Streaming (#1) ..............................................   "PS VR Audio Mic"
            Alternate Setting   1b
            Number of Endpoints   1
            Interface Class:   1   (Audio)
            Interface Subclass;   2   (Streaming)
            Interface Protocol:   0
            Audio Control Class Specific Header   
                Audio Stream General   
                    Endpoint Terminal ID:   3
                    Delay:   0 frames     (Delay NOT SUPPORTED)
                    Format Tag:   0x0001 (PCM)
            Audio Class Specific Audio Data Format   
                Audio Stream Format Type Desc.   
                    Format Type:   1 PCM
                    Number Of Channels:   1 MONO
                    Sub Frame Size:   2
                    Bit Resolution:   16
                    Sample Frequency Type:   0x01 (Discrete)
                    Sample Frequency:   48000 Hz
            Endpoint 0x82 - Isochronous Input   
                Address:   0x82  (IN)
                Attributes:   0x05  (Isochronous asynchronous data endpoint)
                Max Packet Size:   192
                Polling Interval:   1 ms
            Class-Specific AS Audio EndPoint   
                Attributes:   0x80    MaxPacketsOnly
                bLockDelayUnits:   0x00  (UNDEFINED)
                wLockDelay:   0 
        Interface #3 - Audio/Streaming ..............................................   "PS VR Audio Chat"
            Alternate Setting   0
            Number of Endpoints   0
            Interface Class:   1   (Audio)
            Interface Subclass;   2   (Streaming)
            Interface Protocol:   0
        Interface #3 - Audio/Streaming (#1) ..............................................   "PS VR Audio Chat"
            Alternate Setting   1
            Number of Endpoints   1
            Interface Class:   1   (Audio)
            Interface Subclass;   2   (Streaming)
            Interface Protocol:   0
            Audio Control Class Specific Header   
                Audio Stream General   
                    Endpoint Terminal ID:   2
                    Delay:   0 frames     (Delay NOT SUPPORTED)
                    Format Tag:   0x0001 (PCM)
            Audio Class Specific Audio Data Format   
                Audio Stream Format Type Desc.   
                    Format Type:   1 PCM
                    Number Of Channels:   2 STEREO
                    Sub Frame Size:   2
                    Bit Resolution:   16
                    Sample Frequency Type:   0x01 (Discrete)
                    Sample Frequency:   48000 Hz
            Endpoint 0x02 - Isochronous Output   
                Address:   0x02  (OUT)
                Attributes:   0x05  (Isochronous asynchronous data endpoint)
                Max Packet Size:   64
                Polling Interval:   1 ms
            Class-Specific AS Audio EndPoint   
                Attributes:   0x80    MaxPacketsOnly
                bLockDelayUnits:   0x00  (UNDEFINED)
                wLockDelay:   0 
        Interface #4 - HID ..............................................   "PS VR Sensor"
            Alternate Setting   0
            Number of Endpoints   1
            Interface Class:   3   (HID)
            Interface Subclass;   0
            Interface Protocol:   0
            HID Descriptor   
                Descriptor Version Number:   0x0111
                Country Code:   0
                Descriptor Count:   1
                Descriptor 1   
                    Type:   0x22  (Report Descriptor)
                    Length (interface does not currently exist):   21
            Endpoint 0x83 - Interrupt Input   
                Address:   0x83  (IN)
                Attributes:   0x03  (Interrupt)
                Max Packet Size:   64
                Polling Interval:   1 ms
        Interface #5 - HID ..............................................   "PS VR Control"
            Alternate Setting   0
            Number of Endpoints   2
            Interface Class:   3   (HID)
            Interface Subclass;   0
            Interface Protocol:   0
            HID Descriptor   
                Descriptor Version Number:   0x0111
                Country Code:   0
                Descriptor Count:   1
                Descriptor 1   
                    Type:   0x22  (Report Descriptor)
                    Length (interface does not currently exist):   23
            Endpoint 0x84 - Interrupt Input   
                Address:   0x84  (IN)
                Attributes:   0x03  (Interrupt)
                Max Packet Size:   64
                Polling Interval:   1 ms
            Endpoint 0x04 - Interrupt Output   
                Address:   0x04  (OUT)
                Attributes:   0x03  (Interrupt)
                Max Packet Size:   64
                Polling Interval:   1 ms
        Interface #6 - Vendor-specific ..............................................   "PS VR H.264"
            Alternate Setting   0
            Number of Endpoints   0
            Interface Class:   255   (Vendor-specific)
            Interface Subclass;   0   (Vendor-specific)
            Interface Protocol:   0
        Interface #6 - Vendor-specific (#1) ..............................................   "PS VR H.264"
            Alternate Setting   1
            Number of Endpoints   1
            Interface Class:   255   (Vendor-specific)
            Interface Subclass;   0   (Vendor-specific)
            Interface Protocol:   0
            Endpoint 0x05 - Isochronous Output   
                Address:   0x05  (OUT)
                Attributes:   0x05  (Isochronous asynchronous data endpoint)
                Max Packet Size:   1023
                Polling Interval:   1 ms
        Interface #7 - Vendor-specific ..............................................   "PS VR BulkIn"
            Alternate Setting   0
            Number of Endpoints   1
            Interface Class:   255   (Vendor-specific)
            Interface Subclass;   1   (Vendor-specific)
            Interface Protocol:   0
            Endpoint 0x87 - Bulk Input   
                Address:   0x87  (IN)
                Attributes:   0x02  (Bulk)
                Max Packet Size:   64
                Polling Interval:   0 ms
        Interface #8 - HID ..............................................   "PS VR Control2"
            Alternate Setting   0
            Number of Endpoints   2
            Interface Class:   3   (HID)
            Interface Subclass;   0
            Interface Protocol:   0
            HID Descriptor   
                Descriptor Version Number:   0x0111
                Country Code:   0
                Descriptor Count:   1
                Descriptor 1   
                    Type:   0x22  (Report Descriptor)
                    Length (interface does not currently exist):   159
            Endpoint 0x86 - Interrupt Input   
                Address:   0x86  (IN)
                Attributes:   0x03  (Interrupt)
                Max Packet Size:   64
                Polling Interval:   1 ms
            Endpoint 0x06 - Interrupt Output   
                Address:   0x06  (OUT)
                Attributes:   0x03  (Interrupt)
                Max Packet Size:   64
                Polling Interval:   1 ms
```


# USB Device Tree Viewer
```

    =========================== USB Port2 ===========================

Connection Status        : 0x01 (Device is connected)
Port Chain               : 3-2
Properties               : 0x01
 IsUserConnectable       : yes
 PortIsDebugCapable      : no
 PortHasMultiCompanions  : no
ConnectionIndex          : 2
CompanionIndex           : 0
 CompanionHubSymLnk      : USB#ROOT_HUB30#4&183139cc&0&0#{f18a0e88-c30c-11d0-8815-00a0c906bed8}
 CompanionPortNumber     : 13

      ======================== USB Device ========================

        +++++++++++++++++ Device Information ++++++++++++++++++
Device Description       : USB Composite Device
Device Path              : \\?\usb#vid_054c&pid_09af#5&2d7feb7d&0&2#{a5dcbf10-6530-11d2-901f-00c04fb951ed}
Device ID                : USB\VID_054C&PID_09AF\5&2D7FEB7D&0&2
Driver KeyName           : {36fc9e60-c465-11cf-8056-444553540000}\0013 (GUID_DEVCLASS_USB)
Driver                   : C:\WINDOWS\System32\drivers\usbccgp.sys (Version: 10.0.14393.0  Date: 2016-07-16)
Driver Inf               : C:\WINDOWS\inf\usb.inf
Legacy BusType           : PNPBus
Class                    : USB
Service                  : usbccgp
Enumerator               : USB
Location Info            : Port_#0002.Hub_#0002
Location IDs             : PCIROOT(0)#PCI(1400)#USBROOT(0)#USB(2), ACPI(_SB_)#ACPI(PCI0)#ACPI(XHCI)#ACPI(URTH)#ACPI(HSP1)
Container ID             : {90079eb1-90de-11e6-82c7-001500e9ad35}
Manufacturer Info        : (標準 USB ホスト コントローラー)
Capabilities             : 0x84 (Removable, SurpriseRemovalOK)
Address                  : 2
Problem Code             : 0
Power State              : D0 (supported: D0, D3, wake from D0)
 Child Device 1          : PS VR H.264
  Device ID              : USB\VID_054C&PID_09AF&MI_06\6&2AF161A0&0&0006
 Child Device 2          : PS VR BulkIn
  Device ID              : USB\VID_054C&PID_09AF&MI_07\6&2AF161A0&0&0007
 Child Device 3          : USB 入力デバイス
  Device ID              : USB\VID_054C&PID_09AF&MI_08\6&2AF161A0&0&0008
  Class                  : HIDClass
   Child Device 1        : HID 準拠ベンダー定義デバイス
    Device ID            : HID\VID_054C&PID_09AF&MI_08&COL03\7&3007DA7B&0&0002
    Class                : HIDClass
   Child Device 2        : HID 準拠ベンダー定義デバイス
    Device ID            : HID\VID_054C&PID_09AF&MI_08&COL01\7&3007DA7B&0&0000
    Class                : HIDClass
   Child Device 3        : HID 準拠ベンダー定義デバイス
    Device ID            : HID\VID_054C&PID_09AF&MI_08&COL02\7&3007DA7B&0&0001
    Class                : HIDClass
 Child Device 4          : USB 入力デバイス
  Device ID              : USB\VID_054C&PID_09AF&MI_04\6&2AF161A0&0&0004
  Class                  : HIDClass
   Child Device 1        : HID 準拠ベンダー定義デバイス
    Device ID            : HID\VID_054C&PID_09AF&MI_04\7&23BA5286&0&0000
    Class                : HIDClass
 Child Device 5          : PS VR 3D Audio
  Device ID              : USB\VID_054C&PID_09AF&MI_00\6&2AF161A0&0&0000
 Child Device 6          : USB 入力デバイス
  Device ID              : USB\VID_054C&PID_09AF&MI_05\6&2AF161A0&0&0005
  Class                  : HIDClass
   Child Device 1        : HID 準拠ベンダー定義デバイス
    Device ID            : HID\VID_054C&PID_09AF&MI_05\7&3B7DDECB&0&0000
    Class                : HIDClass
 Child Device 7          : USB オーディオ デバイス
  Device ID              : USB\VID_054C&PID_09AF&MI_01\6&2AF161A0&0&0001
  Class                  : MEDIA
   Child Device 1        : オーディオ エンドポイント
    Device ID            : SWD\MMDEVAPI\{0.0.0.00000000}.{002C2D0D-1C9C-44E2-912B-99892F81A5FB}
    Class                : AudioEndpoint
   Child Device 2        : オーディオ エンドポイント
    Device ID            : SWD\MMDEVAPI\{0.0.1.00000000}.{24B11678-A3C1-49A0-9858-788152E9D5DC}
    Class                : AudioEndpoint

        ---------------- Connection Information ---------------
Connection Index         : 0x02 (2)
Connection Status        : 0x01 (DeviceConnected)
Current Config Value     : 0x01
Device Address           : 0x08 (8)
Is Hub                   : 0x00 (no)
Number Of Open Pipes     : 0x06 (6)
Device Bus Speed         : 0x02 (High-Speed)
Pipe0ScheduleOffset      : 0x00 (0)
Pipe1ScheduleOffset      : 0x00 (0)
Pipe2ScheduleOffset      : 0x00 (0)
Pipe3ScheduleOffset      : 0x00 (0)
Pipe4ScheduleOffset      : 0x00 (0)
Pipe5ScheduleOffset      : 0x00 (0)

        --------------- Connection Information V2 -------------
Connection Index         : 0x02 (2)
Length                   : 0x10 (16 bytes)
SupportedUsbProtocols    : 0x03
 Usb110                  : 1 (yes)
 Usb200                  : 1 (yes)
 Usb300                  : 0 (no)
 ReservedMBZ             : 0x00
Flags                    : 0x00
 DevIsOpAtSsOrHigher     : 0 (Is not operating at SuperSpeed or higher)
 DevIsSsCapOrHigher      : 0 (Is not SuperSpeed capable or higher)
 DevIsOpAtSsPlusOrHigher : 0 (Is not operating at SuperSpeedPlus or higher)
 DevIsSsPlusCapOrHigher  : 0 (Is not SuperSpeedPlus capable or higher)
 ReservedMBZ             : 0x00

        ------------------ Device Descriptor ------------------
bLength                  : 0x12 (18 bytes)
bDescriptorType          : 0x01 (Device Descriptor)
bcdUSB                   : 0x200 (USB Version 2.00)
bDeviceClass             : 0x00 (defined by the interface descriptors)
bDeviceSubClass          : 0x00
bDeviceProtocol          : 0x00
bMaxPacketSize0          : 0x40 (64 bytes)
idVendor                 : 0x054C (Sony Corporation)
idProduct                : 0x09AF
bcdDevice                : 0x0107
iManufacturer            : 0x01 (String Descriptor 1)
 Language 0x0409         : "Sony Computer Entertainment Inc."
iProduct                 : 0x02 (String Descriptor 2)
 Language 0x0409         : "PlayStationRVR"
iSerialNumber            : 0x00 (No String Descriptor)
bNumConfigurations       : 0x01

        ------------------ String Descriptors -----------------
             ------ String Descriptor 0 ------
bLength                  : 0x04 (4 bytes)
bDescriptorType          : 0x03 (String Descriptor)
Language ID[0]           : 0x0409 (English - United States)
             ------ String Descriptor 1 ------
bLength                  : 0x42 (66 bytes)
bDescriptorType          : 0x03 (String Descriptor)
Language 0x0409          : "Sony Computer Entertainment Inc."
             ------ String Descriptor 2 ------
bLength                  : 0x1E (30 bytes)
bDescriptorType          : 0x03 (String Descriptor)
Language 0x0409          : "PlayStationRVR"
             ------ String Descriptor 3 ------
bLength                  : 0x1E (30 bytes)
bDescriptorType          : 0x03 (String Descriptor)
Language 0x0409          : "PS VR 3D Audio"
             ------ String Descriptor 4 ------
bLength                  : 0x18 (24 bytes)
bDescriptorType          : 0x03 (String Descriptor)
Language 0x0409          : "PS VR Audio"
             ------ String Descriptor 5 ------
bLength                  : 0x20 (32 bytes)
bDescriptorType          : 0x03 (String Descriptor)
Language 0x0409          : "PS VR Audio Mic"
             ------ String Descriptor 6 ------
bLength                  : 0x22 (34 bytes)
bDescriptorType          : 0x03 (String Descriptor)
Language 0x0409          : "PS VR Audio Chat"
             ------ String Descriptor 7 ------
bLength                  : 0x1A (26 bytes)
bDescriptorType          : 0x03 (String Descriptor)
Language 0x0409          : "PS VR Sensor"
             ------ String Descriptor 8 ------
bLength                  : 0x1C (28 bytes)
bDescriptorType          : 0x03 (String Descriptor)
Language 0x0409          : "PS VR Control"
             ------ String Descriptor 9 ------
bLength                  : 0x18 (24 bytes)
bDescriptorType          : 0x03 (String Descriptor)
Language 0x0409          : "PS VR H.264"
             ------ String Descriptor 10 ------
bLength                  : 0x1A (26 bytes)
bDescriptorType          : 0x03 (String Descriptor)
Language 0x0409          : "PS VR BulkIn"
             ------ String Descriptor 11 ------
bLength                  : 0x1E (30 bytes)
bDescriptorType          : 0x03 (String Descriptor)
Language 0x0409          : "PS VR Control2"

      ---------------- Configuration Descriptor -----------------
bLength                  : 0x09 (9 bytes)
bDescriptorType          : 0x02 (Configuration Descriptor)
wTotalLength             : 0x017F (383 bytes)
bNumInterfaces           : 0x09
bConfigurationValue      : 0x01
iConfiguration           : 0x00 (No String Descriptor)
bmAttributes             : 0xC0
 D7: Reserved, set 1     : 0x01
 D6: Self Powered        : 0x01 (yes)
 D5: Remote Wakeup       : 0x00 (no)
 D4..0: Reserved, set 0  : 0x00
MaxPower                 : 0x01 (2 mA)

        ---------------- Interface Descriptor -----------------
bLength                  : 0x09 (9 bytes)
bDescriptorType          : 0x04 (Interface Descriptor)
bInterfaceNumber         : 0x00
bAlternateSetting        : 0x00
bNumEndpoints            : 0x00 (Default Control Pipe only)
bInterfaceClass          : 0xFF (Vendor Specific)
bInterfaceSubClass       : 0x00
bInterfaceProtocol       : 0x00
iInterface               : 0x03 (String Descriptor 3)
 Language 0x0409         : "PS VR 3D Audio"

        ---------------- Interface Descriptor -----------------
bLength                  : 0x09 (9 bytes)
bDescriptorType          : 0x04 (Interface Descriptor)
bInterfaceNumber         : 0x00
bAlternateSetting        : 0x01
bNumEndpoints            : 0x01 (1 Endpoint)
bInterfaceClass          : 0xFF (Vendor Specific)
bInterfaceSubClass       : 0x00
bInterfaceProtocol       : 0x00
iInterface               : 0x03 (String Descriptor 3)
 Language 0x0409         : "PS VR 3D Audio"

        ----------------- Endpoint Descriptor -----------------
bLength                  : 0x07 (7 bytes)
bDescriptorType          : 0x05 (Endpoint Descriptor)
bEndpointAddress         : 0x01 (Direction=OUT EndpointID=1)
bmAttributes             : 0x05 (TransferType=Isochronous  SyncType=Asynchronous  EndpointType=Data)
wMaxPacketSize           : 0x0400
 Bits 15..13             : 0x00 (reserved, must be zero)
 Bits 12..11             : 0x00 (0 additional transactions per microframe -> allows 1..1024 bytes per packet)
 Bits 10..0              : 0x400 (1024 bytes per packet)
bInterval                : 0x01 (1 ms)

        ---------------- Interface Descriptor -----------------
bLength                  : 0x09 (9 bytes)
bDescriptorType          : 0x04 (Interface Descriptor)
bInterfaceNumber         : 0x01
bAlternateSetting        : 0x00
bNumEndpoints            : 0x00 (Default Control Pipe only)
bInterfaceClass          : 0x01 (Audio)
bInterfaceSubClass       : 0x01 (Audio Control)
bInterfaceProtocol       : 0x00
iInterface               : 0x04 (String Descriptor 4)
 Language 0x0409         : "PS VR Audio"

        ------ Audio Control Interface Header Descriptor ------
bLength                  : 0x0A (10 bytes)
bDescriptorType          : 0x24 (Audio Interface Descriptor)
bDescriptorSubtype       : 0x01 (Header)
bcdADC                   : 0x0100
wTotalLength             : 0x004A (74 bytes)
bInCollection            : 0x02
baInterfaceNr[1]         : 0x02
baInterfaceNr[2]         : 0x03

        ------- Audio Control Input Terminal Descriptor -------
bLength                  : 0x0C (12 bytes)
bDescriptorType          : 0x24 (Audio Interface Descriptor)
bDescriptorSubtype       : 0x02 (Input Terminal)
bTerminalID              : 0x01
wTerminalType            : 0x0201 (Microphone)
bAssocTerminal           : 0x00
bNrChannels              : 0x01
wChannelConfig           : 0x0000
iChannelNames            : 0x00 (No String Descriptor)
iTerminal                : 0x00 (No String Descriptor)

        -------- Audio Control Feature Unit Descriptor --------
bLength                  : 0x09 (9 bytes)
bDescriptorType          : 0x24 (Audio Interface Descriptor)
bDescriptorSubtype       : 0x06 (Feature Unit)
bUnitID                  : 0x05 (5)
bSourceID                : 0x01 (1)
bControlSize             : 0x01 (1 byte per control)
bmaControls[0]           : 0x03
 D0: Mute                : 1 (yes)
 D1: Volume              : 1 (yes)
 D2: Bass                : 0 (no)
 D3: Mid                 : 0 (no)
 D4: Treble              : 0 (no)
 D5: Graphic Equalizer   : 0 (no)
 D6: Automatic Gain      : 0 (no)
 D7: Delay               : 0 (no)
bmaControls[1]           : 0x00
 D0: Mute                : 0 (no)
 D1: Volume              : 0 (no)
 D2: Bass                : 0 (no)
 D3: Mid                 : 0 (no)
 D4: Treble              : 0 (no)
 D5: Graphic Equalizer   : 0 (no)
 D6: Automatic Gain      : 0 (no)
 D7: Delay               : 0 (no)
iFeature                 : 0x00 (No String Descriptor)

        ------- Audio Control Output Terminal Descriptor ------
bLength                  : 0x09 (9 bytes)
bDescriptorType          : 0x24 (Audio Interface Descriptor)
bDescriptorSubtype       : 0x03 (Output Terminal)
bTerminalID              : 0x03
wTerminalType            : 0x0101 (USB streaming)
bAssocTerminal           : 0x00 (0)
bSourceID                : 0x05 (5)
iTerminal                : 0x00 (No String Descriptor)

        ------- Audio Control Input Terminal Descriptor -------
bLength                  : 0x0C (12 bytes)
bDescriptorType          : 0x24 (Audio Interface Descriptor)
bDescriptorSubtype       : 0x02 (Input Terminal)
bTerminalID              : 0x02
wTerminalType            : 0x0101 (USB streaming)
bAssocTerminal           : 0x00
bNrChannels              : 0x02
wChannelConfig           : 0x0003
iChannelNames            : 0x00 (No String Descriptor)
iTerminal                : 0x00 (No String Descriptor)

        -------- Audio Control Feature Unit Descriptor --------
bLength                  : 0x0D (13 bytes)
bDescriptorType          : 0x24 (Audio Interface Descriptor)
bDescriptorSubtype       : 0x06 (Feature Unit)
bUnitID                  : 0x06 (6)
bSourceID                : 0x02 (2)
bControlSize             : 0x02 (2 bytes per control)
bmaControls[0]           : 0x01, 0x00
 D0: Mute                : 1 (yes)
 D1: Volume              : 0 (no)
 D2: Bass                : 0 (no)
 D3: Mid                 : 0 (no)
 D4: Treble              : 0 (no)
 D5: Graphic Equalizer   : 0 (no)
 D6: Automatic Gain      : 0 (no)
 D7: Delay               : 0 (no)
 D8: Bass Boost          : 0 (no)
 D9: Loudness            : 0 (no)
 D10: Reserved           : 0 (no)
 D11: Reserved           : 0 (no)
 D12: Reserved           : 0 (no)
 D13: Reserved           : 0 (no)
 D14: Reserved           : 0 (no)
 D15: Reserved           : 0 (no)
bmaControls[1]           : 0x02, 0x00
 D0: Mute                : 0 (no)
 D1: Volume              : 1 (yes)
 D2: Bass                : 0 (no)
 D3: Mid                 : 0 (no)
 D4: Treble              : 0 (no)
 D5: Graphic Equalizer   : 0 (no)
 D6: Automatic Gain      : 0 (no)
 D7: Delay               : 0 (no)
 D8: Bass Boost          : 0 (no)
 D9: Loudness            : 0 (no)
 D10: Reserved           : 0 (no)
 D11: Reserved           : 0 (no)
 D12: Reserved           : 0 (no)
 D13: Reserved           : 0 (no)
 D14: Reserved           : 0 (no)
 D15: Reserved           : 0 (no)
bmaControls[2]           : 0x02, 0x00
 D0: Mute                : 0 (no)
 D1: Volume              : 1 (yes)
 D2: Bass                : 0 (no)
 D3: Mid                 : 0 (no)
 D4: Treble              : 0 (no)
 D5: Graphic Equalizer   : 0 (no)
 D6: Automatic Gain      : 0 (no)
 D7: Delay               : 0 (no)
 D8: Bass Boost          : 0 (no)
 D9: Loudness            : 0 (no)
 D10: Reserved           : 0 (no)
 D11: Reserved           : 0 (no)
 D12: Reserved           : 0 (no)
 D13: Reserved           : 0 (no)
 D14: Reserved           : 0 (no)
 D15: Reserved           : 0 (no)
iFeature                 : 0x00 (No String Descriptor)

        ------- Audio Control Output Terminal Descriptor ------
bLength                  : 0x09 (9 bytes)
bDescriptorType          : 0x24 (Audio Interface Descriptor)
bDescriptorSubtype       : 0x03 (Output Terminal)
bTerminalID              : 0x04
wTerminalType            : 0x0301 (Speaker)
bAssocTerminal           : 0x00 (0)
bSourceID                : 0x06 (6)
iTerminal                : 0x00 (No String Descriptor)

        ---------------- Interface Descriptor -----------------
bLength                  : 0x09 (9 bytes)
bDescriptorType          : 0x04 (Interface Descriptor)
bInterfaceNumber         : 0x02
bAlternateSetting        : 0x00
bNumEndpoints            : 0x00 (Default Control Pipe only)
bInterfaceClass          : 0x01 (Audio)
bInterfaceSubClass       : 0x02 (Audio Streaming)
bInterfaceProtocol       : 0x00
iInterface               : 0x05 (String Descriptor 5)
 Language 0x0409         : "PS VR Audio Mic"

        ---------------- Interface Descriptor -----------------
bLength                  : 0x09 (9 bytes)
bDescriptorType          : 0x04 (Interface Descriptor)
bInterfaceNumber         : 0x02
bAlternateSetting        : 0x01
bNumEndpoints            : 0x01 (1 Endpoint)
bInterfaceClass          : 0x01 (Audio)
bInterfaceSubClass       : 0x02 (Audio Streaming)
bInterfaceProtocol       : 0x00
iInterface               : 0x05 (String Descriptor 5)
 Language 0x0409         : "PS VR Audio Mic"

        -------- Audio Streaming Interface Descriptor ---------
bLength                  : 0x07 (7 bytes)
bDescriptorType          : 0x24 (Audio Interface Descriptor)
bDescriptorSubtype       : 0x01
bTerminalLink            : 0x03
bDelay                   : 0x00
wFormatTag               : 0x0001 (PCM)

        ------- Audio Streaming Format Type Descriptor --------
bLength                  : 0x0B (11 bytes)
bDescriptorType          : 0x24 (Audio Interface Descriptor)
bDescriptorSubtype       : 0x02 (Format Type)
bFormatType              : 0x01
bNrChannels              : 0x01 (1 channel)
bSubframeSize            : 0x02 (2 bytes per subframe)
bBitResolution           : 0x10 (16 bits per sample)
bSamFreqType             : 0x01 (supports 1 sample frequence)
tSamFreq[1]              : 0x0BB80 (48000 Hz)

        ----------------- Endpoint Descriptor -----------------
bLength                  : 0x09 (9 bytes)
bDescriptorType          : 0x05 (Endpoint Descriptor)
bEndpointAddress         : 0x82 (Direction=IN EndpointID=2)
bmAttributes             : 0x05 (TransferType=Isochronous  SyncType=Asynchronous  EndpointType=Data)
wMaxPacketSize           : 0x00C0
 Bits 15..13             : 0x00 (reserved, must be zero)
 Bits 12..11             : 0x00 (0 additional transactions per microframe -> allows 1..1024 bytes per packet)
 Bits 10..0              : 0xC0 (192 bytes per packet)
bInterval                : 0x04 (4 ms)
bRefresh                 : 0x00
bSynchAddress            : 0x00

        ----------- Audio Data Endpoint Descriptor ------------
bLength                  : 0x07 (7 bytes)
bDescriptorType          : 0x25 (Audio Endpoint Descriptor)
bDescriptorSubtype       : 0x01 (General)
bmAttributes             : 0x80
bLockDelayUnits          : 0x00
wLockDelay               : 0x0000

        ---------------- Interface Descriptor -----------------
bLength                  : 0x09 (9 bytes)
bDescriptorType          : 0x04 (Interface Descriptor)
bInterfaceNumber         : 0x03
bAlternateSetting        : 0x00
bNumEndpoints            : 0x00 (Default Control Pipe only)
bInterfaceClass          : 0x01 (Audio)
bInterfaceSubClass       : 0x02 (Audio Streaming)
bInterfaceProtocol       : 0x00
iInterface               : 0x06 (String Descriptor 6)
 Language 0x0409         : "PS VR Audio Chat"

        ---------------- Interface Descriptor -----------------
bLength                  : 0x09 (9 bytes)
bDescriptorType          : 0x04 (Interface Descriptor)
bInterfaceNumber         : 0x03
bAlternateSetting        : 0x01
bNumEndpoints            : 0x01 (1 Endpoint)
bInterfaceClass          : 0x01 (Audio)
bInterfaceSubClass       : 0x02 (Audio Streaming)
bInterfaceProtocol       : 0x00
iInterface               : 0x06 (String Descriptor 6)
 Language 0x0409         : "PS VR Audio Chat"

        -------- Audio Streaming Interface Descriptor ---------
bLength                  : 0x07 (7 bytes)
bDescriptorType          : 0x24 (Audio Interface Descriptor)
bDescriptorSubtype       : 0x01
bTerminalLink            : 0x02
bDelay                   : 0x00
wFormatTag               : 0x0001 (PCM)

        ------- Audio Streaming Format Type Descriptor --------
bLength                  : 0x0B (11 bytes)
bDescriptorType          : 0x24 (Audio Interface Descriptor)
bDescriptorSubtype       : 0x02 (Format Type)
bFormatType              : 0x01
bNrChannels              : 0x02 (2 channels)
bSubframeSize            : 0x02 (2 bytes per subframe)
bBitResolution           : 0x10 (16 bits per sample)
bSamFreqType             : 0x01 (supports 1 sample frequence)
tSamFreq[1]              : 0x0BB80 (48000 Hz)

        ----------------- Endpoint Descriptor -----------------
bLength                  : 0x09 (9 bytes)
bDescriptorType          : 0x05 (Endpoint Descriptor)
bEndpointAddress         : 0x02 (Direction=OUT EndpointID=2)
bmAttributes             : 0x05 (TransferType=Isochronous  SyncType=Asynchronous  EndpointType=Data)
wMaxPacketSize           : 0x00C0
 Bits 15..13             : 0x00 (reserved, must be zero)
 Bits 12..11             : 0x00 (0 additional transactions per microframe -> allows 1..1024 bytes per packet)
 Bits 10..0              : 0xC0 (192 bytes per packet)
bInterval                : 0x04 (4 ms)
bRefresh                 : 0x00
bSynchAddress            : 0x00

        ----------- Audio Data Endpoint Descriptor ------------
bLength                  : 0x07 (7 bytes)
bDescriptorType          : 0x25 (Audio Endpoint Descriptor)
bDescriptorSubtype       : 0x01 (General)
bmAttributes             : 0x80
bLockDelayUnits          : 0x00
wLockDelay               : 0x0000

        ---------------- Interface Descriptor -----------------
bLength                  : 0x09 (9 bytes)
bDescriptorType          : 0x04 (Interface Descriptor)
bInterfaceNumber         : 0x04
bAlternateSetting        : 0x00
bNumEndpoints            : 0x01 (1 Endpoint)
bInterfaceClass          : 0x03 (HID - Human Interface Device)
bInterfaceSubClass       : 0x00 (None)
bInterfaceProtocol       : 0x00 (None)
iInterface               : 0x07 (String Descriptor 7)
 Language 0x0409         : "PS VR Sensor"

        ------------------- HID Descriptor --------------------
bLength                  : 0x09 (9 bytes)
bDescriptorType          : 0x21 (HID Descriptor)
bcdHID                   : 0x0111 (HID Version 1.11)
bCountryCode             : 0x00 (00 = not localized)
bNumDescriptors          : 0x01
Descriptor 1:
bDescriptorType          : 0x22 (Class=Report)
wDescriptorLength        : 0x0015 (21 bytes)
Error reading descriptor : ERROR_INVALID_PARAMETER

        ----------------- Endpoint Descriptor -----------------
bLength                  : 0x07 (7 bytes)
bDescriptorType          : 0x05 (Endpoint Descriptor)
bEndpointAddress         : 0x83 (Direction=IN EndpointID=3)
bmAttributes             : 0x03 (TransferType=Interrupt)
wMaxPacketSize           : 0x0040
 Bits 15..13             : 0x00 (reserved, must be zero)
 Bits 12..11             : 0x00 (0 additional transactions per microframe -> allows 1..1024 bytes per packet)
 Bits 10..0              : 0x40 (64 bytes per packet)
bInterval                : 0x03 (3 ms)

        ---------------- Interface Descriptor -----------------
bLength                  : 0x09 (9 bytes)
bDescriptorType          : 0x04 (Interface Descriptor)
bInterfaceNumber         : 0x05
bAlternateSetting        : 0x00
bNumEndpoints            : 0x02 (2 Endpoints)
bInterfaceClass          : 0x03 (HID - Human Interface Device)
bInterfaceSubClass       : 0x00 (None)
bInterfaceProtocol       : 0x00 (None)
iInterface               : 0x08 (String Descriptor 8)
 Language 0x0409         : "PS VR Control"

        ------------------- HID Descriptor --------------------
bLength                  : 0x09 (9 bytes)
bDescriptorType          : 0x21 (HID Descriptor)
bcdHID                   : 0x0111 (HID Version 1.11)
bCountryCode             : 0x00 (00 = not localized)
bNumDescriptors          : 0x01
Descriptor 1:
bDescriptorType          : 0x22 (Class=Report)
wDescriptorLength        : 0x0017 (23 bytes)
Error reading descriptor : ERROR_INVALID_PARAMETER

        ----------------- Endpoint Descriptor -----------------
bLength                  : 0x07 (7 bytes)
bDescriptorType          : 0x05 (Endpoint Descriptor)
bEndpointAddress         : 0x84 (Direction=IN EndpointID=4)
bmAttributes             : 0x03 (TransferType=Interrupt)
wMaxPacketSize           : 0x0040
 Bits 15..13             : 0x00 (reserved, must be zero)
 Bits 12..11             : 0x00 (0 additional transactions per microframe -> allows 1..1024 bytes per packet)
 Bits 10..0              : 0x40 (64 bytes per packet)
bInterval                : 0x04 (4 ms)

        ----------------- Endpoint Descriptor -----------------
bLength                  : 0x07 (7 bytes)
bDescriptorType          : 0x05 (Endpoint Descriptor)
bEndpointAddress         : 0x04 (Direction=OUT EndpointID=4)
bmAttributes             : 0x03 (TransferType=Interrupt)
wMaxPacketSize           : 0x0040
 Bits 15..13             : 0x00 (reserved, must be zero)
 Bits 12..11             : 0x00 (0 additional transactions per microframe -> allows 1..1024 bytes per packet)
 Bits 10..0              : 0x40 (64 bytes per packet)
bInterval                : 0x04 (4 ms)

        ---------------- Interface Descriptor -----------------
bLength                  : 0x09 (9 bytes)
bDescriptorType          : 0x04 (Interface Descriptor)
bInterfaceNumber         : 0x06
bAlternateSetting        : 0x00
bNumEndpoints            : 0x00 (Default Control Pipe only)
bInterfaceClass          : 0xFF (Vendor Specific)
bInterfaceSubClass       : 0x00
bInterfaceProtocol       : 0x00
iInterface               : 0x09 (String Descriptor 9)
 Language 0x0409         : "PS VR H.264"

        ---------------- Interface Descriptor -----------------
bLength                  : 0x09 (9 bytes)
bDescriptorType          : 0x04 (Interface Descriptor)
bInterfaceNumber         : 0x06
bAlternateSetting        : 0x01
bNumEndpoints            : 0x01 (1 Endpoint)
bInterfaceClass          : 0xFF (Vendor Specific)
bInterfaceSubClass       : 0x00
bInterfaceProtocol       : 0x00
iInterface               : 0x09 (String Descriptor 9)
 Language 0x0409         : "PS VR H.264"

        ----------------- Endpoint Descriptor -----------------
bLength                  : 0x07 (7 bytes)
bDescriptorType          : 0x05 (Endpoint Descriptor)
bEndpointAddress         : 0x05 (Direction=OUT EndpointID=5)
bmAttributes             : 0x05 (TransferType=Isochronous  SyncType=Asynchronous  EndpointType=Data)
wMaxPacketSize           : 0x0400
 Bits 15..13             : 0x00 (reserved, must be zero)
 Bits 12..11             : 0x00 (0 additional transactions per microframe -> allows 1..1024 bytes per packet)
 Bits 10..0              : 0x400 (1024 bytes per packet)
bInterval                : 0x03 (3 ms)

        ---------------- Interface Descriptor -----------------
bLength                  : 0x09 (9 bytes)
bDescriptorType          : 0x04 (Interface Descriptor)
bInterfaceNumber         : 0x06
bAlternateSetting        : 0x02
bNumEndpoints            : 0x01 (1 Endpoint)
bInterfaceClass          : 0xFF (Vendor Specific)
bInterfaceSubClass       : 0x00
bInterfaceProtocol       : 0x00
iInterface               : 0x00 (No String Descriptor)

        ----------------- Endpoint Descriptor -----------------
bLength                  : 0x07 (7 bytes)
bDescriptorType          : 0x05 (Endpoint Descriptor)
bEndpointAddress         : 0x05 (Direction=OUT EndpointID=5)
bmAttributes             : 0x05 (TransferType=Isochronous  SyncType=Asynchronous  EndpointType=Data)
wMaxPacketSize           : 0x0400
 Bits 15..13             : 0x00 (reserved, must be zero)
 Bits 12..11             : 0x00 (0 additional transactions per microframe -> allows 1..1024 bytes per packet)
 Bits 10..0              : 0x400 (1024 bytes per packet)
bInterval                : 0x02 (2 ms)

        ---------------- Interface Descriptor -----------------
bLength                  : 0x09 (9 bytes)
bDescriptorType          : 0x04 (Interface Descriptor)
bInterfaceNumber         : 0x06
bAlternateSetting        : 0x03
bNumEndpoints            : 0x01 (1 Endpoint)
bInterfaceClass          : 0xFF (Vendor Specific)
bInterfaceSubClass       : 0x00
bInterfaceProtocol       : 0x00
iInterface               : 0x00 (No String Descriptor)

        ----------------- Endpoint Descriptor -----------------
bLength                  : 0x07 (7 bytes)
bDescriptorType          : 0x05 (Endpoint Descriptor)
bEndpointAddress         : 0x05 (Direction=OUT EndpointID=5)
bmAttributes             : 0x05 (TransferType=Isochronous  SyncType=Asynchronous  EndpointType=Data)
wMaxPacketSize           : 0x0400
 Bits 15..13             : 0x00 (reserved, must be zero)
 Bits 12..11             : 0x00 (0 additional transactions per microframe -> allows 1..1024 bytes per packet)
 Bits 10..0              : 0x400 (1024 bytes per packet)
bInterval                : 0x01 (1 ms)

        ---------------- Interface Descriptor -----------------
bLength                  : 0x09 (9 bytes)
bDescriptorType          : 0x04 (Interface Descriptor)
bInterfaceNumber         : 0x07
bAlternateSetting        : 0x00
bNumEndpoints            : 0x01 (1 Endpoint)
bInterfaceClass          : 0xFF (Vendor Specific)
bInterfaceSubClass       : 0x01
bInterfaceProtocol       : 0x00
iInterface               : 0x0A (String Descriptor 10)
 Language 0x0409         : "PS VR BulkIn"

        ----------------- Endpoint Descriptor -----------------
bLength                  : 0x07 (7 bytes)
bDescriptorType          : 0x05 (Endpoint Descriptor)
bEndpointAddress         : 0x87 (Direction=IN EndpointID=7)
bmAttributes             : 0x02 (TransferType=Bulk)
wMaxPacketSize           : 0x0200 (max 512 bytes)
bInterval                : 0x00 (never NAKs)

        ---------------- Interface Descriptor -----------------
bLength                  : 0x09 (9 bytes)
bDescriptorType          : 0x04 (Interface Descriptor)
bInterfaceNumber         : 0x08
bAlternateSetting        : 0x00
bNumEndpoints            : 0x02 (2 Endpoints)
bInterfaceClass          : 0x03 (HID - Human Interface Device)
bInterfaceSubClass       : 0x00 (None)
bInterfaceProtocol       : 0x00 (None)
iInterface               : 0x0B (String Descriptor 11)
 Language 0x0409         : "PS VR Control2"

        ------------------- HID Descriptor --------------------
bLength                  : 0x09 (9 bytes)
bDescriptorType          : 0x21 (HID Descriptor)
bcdHID                   : 0x0111 (HID Version 1.11)
bCountryCode             : 0x00 (00 = not localized)
bNumDescriptors          : 0x01
Descriptor 1:
bDescriptorType          : 0x22 (Class=Report)
wDescriptorLength        : 0x009F (159 bytes)
Error reading descriptor : ERROR_INVALID_PARAMETER

        ----------------- Endpoint Descriptor -----------------
bLength                  : 0x07 (7 bytes)
bDescriptorType          : 0x05 (Endpoint Descriptor)
bEndpointAddress         : 0x86 (Direction=IN EndpointID=6)
bmAttributes             : 0x03 (TransferType=Interrupt)
wMaxPacketSize           : 0x0040
 Bits 15..13             : 0x00 (reserved, must be zero)
 Bits 12..11             : 0x00 (0 additional transactions per microframe -> allows 1..1024 bytes per packet)
 Bits 10..0              : 0x40 (64 bytes per packet)
bInterval                : 0x04 (4 ms)

        ----------------- Endpoint Descriptor -----------------
bLength                  : 0x07 (7 bytes)
bDescriptorType          : 0x05 (Endpoint Descriptor)
bEndpointAddress         : 0x06 (Direction=OUT EndpointID=6)
bmAttributes             : 0x03 (TransferType=Interrupt)
wMaxPacketSize           : 0x0040
 Bits 15..13             : 0x00 (reserved, must be zero)
 Bits 12..11             : 0x00 (0 additional transactions per microframe -> allows 1..1024 bytes per packet)
 Bits 10..0              : 0x40 (64 bytes per packet)
bInterval                : 0x04 (4 ms)

      ---------- Other Speed Configuration Descriptor -----------
bLength                  : 0x09 (9 bytes)
bDescriptorType          : 0x07 (Other_speed_configuration Descriptor)
wTotalLength             : 0x015F (351 bytes)
bNumInterfaces           : 0x09
bConfigurationValue      : 0x01
iConfiguration           : 0x00 (No String Descriptor)
bmAttributes             : 0xC0
 D7: Reserved, set 1     : 0x01
 D6: Self Powered        : 0x01 (yes)
 D5: Remote Wakeup       : 0x00 (no)
 D4..0: Reserved, set 0  : 0x00
MaxPower                 : 0x01 (2 mA)

        ---------------- Interface Descriptor -----------------
bLength                  : 0x09 (9 bytes)
bDescriptorType          : 0x04 (Interface Descriptor)
bInterfaceNumber         : 0x00
bAlternateSetting        : 0x00
bNumEndpoints            : 0x00 (Default Control Pipe only)
bInterfaceClass          : 0xFF (Vendor Specific)
bInterfaceSubClass       : 0x00
bInterfaceProtocol       : 0x00
iInterface               : 0x03 (String Descriptor 3)
 Language 0x0409         : "PS VR 3D Audio"

        ---------------- Interface Descriptor -----------------
bLength                  : 0x09 (9 bytes)
bDescriptorType          : 0x04 (Interface Descriptor)
bInterfaceNumber         : 0x00
bAlternateSetting        : 0x01
bNumEndpoints            : 0x01 (1 Endpoint)
bInterfaceClass          : 0xFF (Vendor Specific)
bInterfaceSubClass       : 0x00
bInterfaceProtocol       : 0x00
iInterface               : 0x03 (String Descriptor 3)
 Language 0x0409         : "PS VR 3D Audio"

        ----------------- Endpoint Descriptor -----------------
bLength                  : 0x07 (7 bytes)
bDescriptorType          : 0x05 (Endpoint Descriptor)
bEndpointAddress         : 0x01 (Direction=OUT EndpointID=1)
bmAttributes             : 0x05 (TransferType=Isochronous  SyncType=Asynchronous  EndpointType=Data)
wMaxPacketSize           : 0x03FF
 Bits 15..13             : 0x00 (reserved, must be zero)
 Bits 12..11             : 0x00 (0 additional transactions per microframe -> allows 1..1024 bytes per packet)
 Bits 10..0              : 0x3FF (1023 bytes per packet)
bInterval                : 0x01 (1 ms)

        ---------------- Interface Descriptor -----------------
bLength                  : 0x09 (9 bytes)
bDescriptorType          : 0x04 (Interface Descriptor)
bInterfaceNumber         : 0x01
bAlternateSetting        : 0x00
bNumEndpoints            : 0x00 (Default Control Pipe only)
bInterfaceClass          : 0x01 (Audio)
bInterfaceSubClass       : 0x01 (Audio Control)
bInterfaceProtocol       : 0x00
iInterface               : 0x04 (String Descriptor 4)
 Language 0x0409         : "PS VR Audio"

        ------ Audio Control Interface Header Descriptor ------
bLength                  : 0x0A (10 bytes)
bDescriptorType          : 0x24 (Audio Interface Descriptor)
bDescriptorSubtype       : 0x01 (Header)
bcdADC                   : 0x0100
wTotalLength             : 0x004A (74 bytes)
bInCollection            : 0x02
baInterfaceNr[1]         : 0x02
baInterfaceNr[2]         : 0x03

        ------- Audio Control Input Terminal Descriptor -------
bLength                  : 0x0C (12 bytes)
bDescriptorType          : 0x24 (Audio Interface Descriptor)
bDescriptorSubtype       : 0x02 (Input Terminal)
bTerminalID              : 0x01
wTerminalType            : 0x0201 (Microphone)
bAssocTerminal           : 0x00
bNrChannels              : 0x01
wChannelConfig           : 0x0000
iChannelNames            : 0x00 (No String Descriptor)
iTerminal                : 0x00 (No String Descriptor)

        -------- Audio Control Feature Unit Descriptor --------
bLength                  : 0x09 (9 bytes)
bDescriptorType          : 0x24 (Audio Interface Descriptor)
bDescriptorSubtype       : 0x06 (Feature Unit)
bUnitID                  : 0x05 (5)
bSourceID                : 0x01 (1)
bControlSize             : 0x01 (1 byte per control)
bmaControls[0]           : 0x03
 D0: Mute                : 1 (yes)
 D1: Volume              : 1 (yes)
 D2: Bass                : 0 (no)
 D3: Mid                 : 0 (no)
 D4: Treble              : 0 (no)
 D5: Graphic Equalizer   : 0 (no)
 D6: Automatic Gain      : 0 (no)
 D7: Delay               : 0 (no)
bmaControls[1]           : 0x00
 D0: Mute                : 0 (no)
 D1: Volume              : 0 (no)
 D2: Bass                : 0 (no)
 D3: Mid                 : 0 (no)
 D4: Treble              : 0 (no)
 D5: Graphic Equalizer   : 0 (no)
 D6: Automatic Gain      : 0 (no)
 D7: Delay               : 0 (no)
iFeature                 : 0x00 (No String Descriptor)

        ------- Audio Control Output Terminal Descriptor ------
bLength                  : 0x09 (9 bytes)
bDescriptorType          : 0x24 (Audio Interface Descriptor)
bDescriptorSubtype       : 0x03 (Output Terminal)
bTerminalID              : 0x03
wTerminalType            : 0x0101 (USB streaming)
bAssocTerminal           : 0x00 (0)
bSourceID                : 0x05 (5)
iTerminal                : 0x00 (No String Descriptor)

        ------- Audio Control Input Terminal Descriptor -------
bLength                  : 0x0C (12 bytes)
bDescriptorType          : 0x24 (Audio Interface Descriptor)
bDescriptorSubtype       : 0x02 (Input Terminal)
bTerminalID              : 0x02
wTerminalType            : 0x0101 (USB streaming)
bAssocTerminal           : 0x00
bNrChannels              : 0x02
wChannelConfig           : 0x0003
iChannelNames            : 0x00 (No String Descriptor)
iTerminal                : 0x00 (No String Descriptor)

        -------- Audio Control Feature Unit Descriptor --------
bLength                  : 0x0D (13 bytes)
bDescriptorType          : 0x24 (Audio Interface Descriptor)
bDescriptorSubtype       : 0x06 (Feature Unit)
bUnitID                  : 0x06 (6)
bSourceID                : 0x02 (2)
bControlSize             : 0x02 (2 bytes per control)
bmaControls[0]           : 0x01, 0x00
 D0: Mute                : 1 (yes)
 D1: Volume              : 0 (no)
 D2: Bass                : 0 (no)
 D3: Mid                 : 0 (no)
 D4: Treble              : 0 (no)
 D5: Graphic Equalizer   : 0 (no)
 D6: Automatic Gain      : 0 (no)
 D7: Delay               : 0 (no)
 D8: Bass Boost          : 0 (no)
 D9: Loudness            : 0 (no)
 D10: Reserved           : 0 (no)
 D11: Reserved           : 0 (no)
 D12: Reserved           : 0 (no)
 D13: Reserved           : 0 (no)
 D14: Reserved           : 0 (no)
 D15: Reserved           : 0 (no)
bmaControls[1]           : 0x02, 0x00
 D0: Mute                : 0 (no)
 D1: Volume              : 1 (yes)
 D2: Bass                : 0 (no)
 D3: Mid                 : 0 (no)
 D4: Treble              : 0 (no)
 D5: Graphic Equalizer   : 0 (no)
 D6: Automatic Gain      : 0 (no)
 D7: Delay               : 0 (no)
 D8: Bass Boost          : 0 (no)
 D9: Loudness            : 0 (no)
 D10: Reserved           : 0 (no)
 D11: Reserved           : 0 (no)
 D12: Reserved           : 0 (no)
 D13: Reserved           : 0 (no)
 D14: Reserved           : 0 (no)
 D15: Reserved           : 0 (no)
bmaControls[2]           : 0x02, 0x00
 D0: Mute                : 0 (no)
 D1: Volume              : 1 (yes)
 D2: Bass                : 0 (no)
 D3: Mid                 : 0 (no)
 D4: Treble              : 0 (no)
 D5: Graphic Equalizer   : 0 (no)
 D6: Automatic Gain      : 0 (no)
 D7: Delay               : 0 (no)
 D8: Bass Boost          : 0 (no)
 D9: Loudness            : 0 (no)
 D10: Reserved           : 0 (no)
 D11: Reserved           : 0 (no)
 D12: Reserved           : 0 (no)
 D13: Reserved           : 0 (no)
 D14: Reserved           : 0 (no)
 D15: Reserved           : 0 (no)
iFeature                 : 0x00 (No String Descriptor)

        ------- Audio Control Output Terminal Descriptor ------
bLength                  : 0x09 (9 bytes)
bDescriptorType          : 0x24 (Audio Interface Descriptor)
bDescriptorSubtype       : 0x03 (Output Terminal)
bTerminalID              : 0x04
wTerminalType            : 0x0301 (Speaker)
bAssocTerminal           : 0x00 (0)
bSourceID                : 0x06 (6)
iTerminal                : 0x00 (No String Descriptor)

        ---------------- Interface Descriptor -----------------
bLength                  : 0x09 (9 bytes)
bDescriptorType          : 0x04 (Interface Descriptor)
bInterfaceNumber         : 0x02
bAlternateSetting        : 0x00
bNumEndpoints            : 0x00 (Default Control Pipe only)
bInterfaceClass          : 0x01 (Audio)
bInterfaceSubClass       : 0x02 (Audio Streaming)
bInterfaceProtocol       : 0x00
iInterface               : 0x05 (String Descriptor 5)
 Language 0x0409         : "PS VR Audio Mic"

        ---------------- Interface Descriptor -----------------
bLength                  : 0x09 (9 bytes)
bDescriptorType          : 0x04 (Interface Descriptor)
bInterfaceNumber         : 0x02
bAlternateSetting        : 0x01
bNumEndpoints            : 0x01 (1 Endpoint)
bInterfaceClass          : 0x01 (Audio)
bInterfaceSubClass       : 0x02 (Audio Streaming)
bInterfaceProtocol       : 0x00
iInterface               : 0x05 (String Descriptor 5)
 Language 0x0409         : "PS VR Audio Mic"

        -------- Audio Streaming Interface Descriptor ---------
bLength                  : 0x07 (7 bytes)
bDescriptorType          : 0x24 (Audio Interface Descriptor)
bDescriptorSubtype       : 0x01
bTerminalLink            : 0x03
bDelay                   : 0x00
wFormatTag               : 0x0001 (PCM)

        ------- Audio Streaming Format Type Descriptor --------
bLength                  : 0x0B (11 bytes)
bDescriptorType          : 0x24 (Audio Interface Descriptor)
bDescriptorSubtype       : 0x02 (Format Type)
bFormatType              : 0x01
bNrChannels              : 0x01 (1 channel)
bSubframeSize            : 0x02 (2 bytes per subframe)
bBitResolution           : 0x10 (16 bits per sample)
bSamFreqType             : 0x01 (supports 1 sample frequence)
tSamFreq[1]              : 0x0BB80 (48000 Hz)

        ----------------- Endpoint Descriptor -----------------
bLength                  : 0x09 (9 bytes)
bDescriptorType          : 0x05 (Endpoint Descriptor)
bEndpointAddress         : 0x82 (Direction=IN EndpointID=2)
bmAttributes             : 0x05 (TransferType=Isochronous  SyncType=Asynchronous  EndpointType=Data)
wMaxPacketSize           : 0x00C0
 Bits 15..13             : 0x00 (reserved, must be zero)
 Bits 12..11             : 0x00 (0 additional transactions per microframe -> allows 1..1024 bytes per packet)
 Bits 10..0              : 0xC0 (192 bytes per packet)
bInterval                : 0x01 (1 ms)
bRefresh                 : 0x00
bSynchAddress            : 0x00

        ----------- Audio Data Endpoint Descriptor ------------
bLength                  : 0x07 (7 bytes)
bDescriptorType          : 0x25 (Audio Endpoint Descriptor)
bDescriptorSubtype       : 0x01 (General)
bmAttributes             : 0x80
bLockDelayUnits          : 0x00
wLockDelay               : 0x0000

        ---------------- Interface Descriptor -----------------
bLength                  : 0x09 (9 bytes)
bDescriptorType          : 0x04 (Interface Descriptor)
bInterfaceNumber         : 0x03
bAlternateSetting        : 0x00
bNumEndpoints            : 0x00 (Default Control Pipe only)
bInterfaceClass          : 0x01 (Audio)
bInterfaceSubClass       : 0x02 (Audio Streaming)
bInterfaceProtocol       : 0x00
iInterface               : 0x06 (String Descriptor 6)
 Language 0x0409         : "PS VR Audio Chat"

        ---------------- Interface Descriptor -----------------
bLength                  : 0x09 (9 bytes)
bDescriptorType          : 0x04 (Interface Descriptor)
bInterfaceNumber         : 0x03
bAlternateSetting        : 0x01
bNumEndpoints            : 0x01 (1 Endpoint)
bInterfaceClass          : 0x01 (Audio)
bInterfaceSubClass       : 0x02 (Audio Streaming)
bInterfaceProtocol       : 0x00
iInterface               : 0x06 (String Descriptor 6)
 Language 0x0409         : "PS VR Audio Chat"

        -------- Audio Streaming Interface Descriptor ---------
bLength                  : 0x07 (7 bytes)
bDescriptorType          : 0x24 (Audio Interface Descriptor)
bDescriptorSubtype       : 0x01
bTerminalLink            : 0x02
bDelay                   : 0x00
wFormatTag               : 0x0001 (PCM)

        ------- Audio Streaming Format Type Descriptor --------
bLength                  : 0x0B (11 bytes)
bDescriptorType          : 0x24 (Audio Interface Descriptor)
bDescriptorSubtype       : 0x02 (Format Type)
bFormatType              : 0x01
bNrChannels              : 0x02 (2 channels)
bSubframeSize            : 0x02 (2 bytes per subframe)
bBitResolution           : 0x10 (16 bits per sample)
bSamFreqType             : 0x01 (supports 1 sample frequence)
tSamFreq[1]              : 0x0BB80 (48000 Hz)

        ----------------- Endpoint Descriptor -----------------
bLength                  : 0x09 (9 bytes)
bDescriptorType          : 0x05 (Endpoint Descriptor)
bEndpointAddress         : 0x02 (Direction=OUT EndpointID=2)
bmAttributes             : 0x05 (TransferType=Isochronous  SyncType=Asynchronous  EndpointType=Data)
wMaxPacketSize           : 0x0040
 Bits 15..13             : 0x00 (reserved, must be zero)
 Bits 12..11             : 0x00 (0 additional transactions per microframe -> allows 1..1024 bytes per packet)
 Bits 10..0              : 0x40 (64 bytes per packet)
bInterval                : 0x01 (1 ms)
bRefresh                 : 0x00
bSynchAddress            : 0x00

        ----------- Audio Data Endpoint Descriptor ------------
bLength                  : 0x07 (7 bytes)
bDescriptorType          : 0x25 (Audio Endpoint Descriptor)
bDescriptorSubtype       : 0x01 (General)
bmAttributes             : 0x80
bLockDelayUnits          : 0x00
wLockDelay               : 0x0000

        ---------------- Interface Descriptor -----------------
bLength                  : 0x09 (9 bytes)
bDescriptorType          : 0x04 (Interface Descriptor)
bInterfaceNumber         : 0x04
bAlternateSetting        : 0x00
bNumEndpoints            : 0x01 (1 Endpoint)
bInterfaceClass          : 0x03 (HID - Human Interface Device)
bInterfaceSubClass       : 0x00 (None)
bInterfaceProtocol       : 0x00 (None)
iInterface               : 0x07 (String Descriptor 7)
 Language 0x0409         : "PS VR Sensor"

        ------------------- HID Descriptor --------------------
bLength                  : 0x09 (9 bytes)
bDescriptorType          : 0x21 (HID Descriptor)
bcdHID                   : 0x0111 (HID Version 1.11)
bCountryCode             : 0x00 (00 = not localized)
bNumDescriptors          : 0x01
Descriptor 1:
bDescriptorType          : 0x22 (Class=Report)
wDescriptorLength        : 0x0015 (21 bytes)
Error reading descriptor : ERROR_INVALID_PARAMETER

        ----------------- Endpoint Descriptor -----------------
bLength                  : 0x07 (7 bytes)
bDescriptorType          : 0x05 (Endpoint Descriptor)
bEndpointAddress         : 0x83 (Direction=IN EndpointID=3)
bmAttributes             : 0x03 (TransferType=Interrupt)
wMaxPacketSize           : 0x0040
 Bits 15..13             : 0x00 (reserved, must be zero)
 Bits 12..11             : 0x00 (0 additional transactions per microframe -> allows 1..1024 bytes per packet)
 Bits 10..0              : 0x40 (64 bytes per packet)
bInterval                : 0x01 (1 ms)

        ---------------- Interface Descriptor -----------------
bLength                  : 0x09 (9 bytes)
bDescriptorType          : 0x04 (Interface Descriptor)
bInterfaceNumber         : 0x05
bAlternateSetting        : 0x00
bNumEndpoints            : 0x02 (2 Endpoints)
bInterfaceClass          : 0x03 (HID - Human Interface Device)
bInterfaceSubClass       : 0x00 (None)
bInterfaceProtocol       : 0x00 (None)
iInterface               : 0x08 (String Descriptor 8)
 Language 0x0409         : "PS VR Control"

        ------------------- HID Descriptor --------------------
bLength                  : 0x09 (9 bytes)
bDescriptorType          : 0x21 (HID Descriptor)
bcdHID                   : 0x0111 (HID Version 1.11)
bCountryCode             : 0x00 (00 = not localized)
bNumDescriptors          : 0x01
Descriptor 1:
bDescriptorType          : 0x22 (Class=Report)
wDescriptorLength        : 0x0017 (23 bytes)
Error reading descriptor : ERROR_INVALID_PARAMETER

        ----------------- Endpoint Descriptor -----------------
bLength                  : 0x07 (7 bytes)
bDescriptorType          : 0x05 (Endpoint Descriptor)
bEndpointAddress         : 0x84 (Direction=IN EndpointID=4)
bmAttributes             : 0x03 (TransferType=Interrupt)
wMaxPacketSize           : 0x0040
 Bits 15..13             : 0x00 (reserved, must be zero)
 Bits 12..11             : 0x00 (0 additional transactions per microframe -> allows 1..1024 bytes per packet)
 Bits 10..0              : 0x40 (64 bytes per packet)
bInterval                : 0x01 (1 ms)

        ----------------- Endpoint Descriptor -----------------
bLength                  : 0x07 (7 bytes)
bDescriptorType          : 0x05 (Endpoint Descriptor)
bEndpointAddress         : 0x04 (Direction=OUT EndpointID=4)
bmAttributes             : 0x03 (TransferType=Interrupt)
wMaxPacketSize           : 0x0040
 Bits 15..13             : 0x00 (reserved, must be zero)
 Bits 12..11             : 0x00 (0 additional transactions per microframe -> allows 1..1024 bytes per packet)
 Bits 10..0              : 0x40 (64 bytes per packet)
bInterval                : 0x01 (1 ms)

        ---------------- Interface Descriptor -----------------
bLength                  : 0x09 (9 bytes)
bDescriptorType          : 0x04 (Interface Descriptor)
bInterfaceNumber         : 0x06
bAlternateSetting        : 0x00
bNumEndpoints            : 0x00 (Default Control Pipe only)
bInterfaceClass          : 0xFF (Vendor Specific)
bInterfaceSubClass       : 0x00
bInterfaceProtocol       : 0x00
iInterface               : 0x09 (String Descriptor 9)
 Language 0x0409         : "PS VR H.264"

        ---------------- Interface Descriptor -----------------
bLength                  : 0x09 (9 bytes)
bDescriptorType          : 0x04 (Interface Descriptor)
bInterfaceNumber         : 0x06
bAlternateSetting        : 0x01
bNumEndpoints            : 0x01 (1 Endpoint)
bInterfaceClass          : 0xFF (Vendor Specific)
bInterfaceSubClass       : 0x00
bInterfaceProtocol       : 0x00
iInterface               : 0x09 (String Descriptor 9)
 Language 0x0409         : "PS VR H.264"

        ----------------- Endpoint Descriptor -----------------
bLength                  : 0x07 (7 bytes)
bDescriptorType          : 0x05 (Endpoint Descriptor)
bEndpointAddress         : 0x05 (Direction=OUT EndpointID=5)
bmAttributes             : 0x05 (TransferType=Isochronous  SyncType=Asynchronous  EndpointType=Data)
wMaxPacketSize           : 0x03FF
 Bits 15..13             : 0x00 (reserved, must be zero)
 Bits 12..11             : 0x00 (0 additional transactions per microframe -> allows 1..1024 bytes per packet)
 Bits 10..0              : 0x3FF (1023 bytes per packet)
bInterval                : 0x01 (1 ms)

        ---------------- Interface Descriptor -----------------
bLength                  : 0x09 (9 bytes)
bDescriptorType          : 0x04 (Interface Descriptor)
bInterfaceNumber         : 0x07
bAlternateSetting        : 0x00
bNumEndpoints            : 0x01 (1 Endpoint)
bInterfaceClass          : 0xFF (Vendor Specific)
bInterfaceSubClass       : 0x01
bInterfaceProtocol       : 0x00
iInterface               : 0x0A (String Descriptor 10)
 Language 0x0409         : "PS VR BulkIn"

        ----------------- Endpoint Descriptor -----------------
bLength                  : 0x07 (7 bytes)
bDescriptorType          : 0x05 (Endpoint Descriptor)
bEndpointAddress         : 0x87 (Direction=IN EndpointID=7)
bmAttributes             : 0x02 (TransferType=Bulk)
wMaxPacketSize           : 0x0040 (max 64 bytes)
bInterval                : 0x00 (never NAKs)

        ---------------- Interface Descriptor -----------------
bLength                  : 0x09 (9 bytes)
bDescriptorType          : 0x04 (Interface Descriptor)
bInterfaceNumber         : 0x08
bAlternateSetting        : 0x00
bNumEndpoints            : 0x02 (2 Endpoints)
bInterfaceClass          : 0x03 (HID - Human Interface Device)
bInterfaceSubClass       : 0x00 (None)
bInterfaceProtocol       : 0x00 (None)
iInterface               : 0x0B (String Descriptor 11)
 Language 0x0409         : "PS VR Control2"

        ------------------- HID Descriptor --------------------
bLength                  : 0x09 (9 bytes)
bDescriptorType          : 0x21 (HID Descriptor)
bcdHID                   : 0x0111 (HID Version 1.11)
bCountryCode             : 0x00 (00 = not localized)
bNumDescriptors          : 0x01
Descriptor 1:
bDescriptorType          : 0x22 (Class=Report)
wDescriptorLength        : 0x009F (159 bytes)
Error reading descriptor : ERROR_INVALID_PARAMETER

        ----------------- Endpoint Descriptor -----------------
bLength                  : 0x07 (7 bytes)
bDescriptorType          : 0x05 (Endpoint Descriptor)
bEndpointAddress         : 0x86 (Direction=IN EndpointID=6)
bmAttributes             : 0x03 (TransferType=Interrupt)
wMaxPacketSize           : 0x0040
 Bits 15..13             : 0x00 (reserved, must be zero)
 Bits 12..11             : 0x00 (0 additional transactions per microframe -> allows 1..1024 bytes per packet)
 Bits 10..0              : 0x40 (64 bytes per packet)
bInterval                : 0x01 (1 ms)

        ----------------- Endpoint Descriptor -----------------
bLength                  : 0x07 (7 bytes)
bDescriptorType          : 0x05 (Endpoint Descriptor)
bEndpointAddress         : 0x06 (Direction=OUT EndpointID=6)
bmAttributes             : 0x03 (TransferType=Interrupt)
wMaxPacketSize           : 0x0040
 Bits 15..13             : 0x00 (reserved, must be zero)
 Bits 12..11             : 0x00 (0 additional transactions per microframe -> allows 1..1024 bytes per packet)
 Bits 10..0              : 0x40 (64 bytes per packet)
bInterval                : 0x01 (1 ms)
```