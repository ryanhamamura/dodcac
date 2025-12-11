# dodcac
Instructions for getting DoD CAC support on Ubuntu

## Pre-requisites
1. Supported card reader:
   - I have an OMNIKEY AG Cardman 3121 and Identiv SCR3500 C that both work
2. DoD Certificates

## Install packages
```sh
sudo apt-get install libpcsclite1 pcscd pcsc-tools
```

### Check card reader is working
From `pcsc-tools` comes a handy tool called `pcsc_scan` that you can use to test that the card reader is working.
The output should look something like this: 

```sh
❯ pcsc_scan
PC/SC device scanner
V 1.7.1 (c) 2001-2022, Ludovic Rousseau <ludovic.rousseau@free.fr>
Using reader plug'n play mechanism
Scanning present readers...
0: Identiv SCR3500 C Contact Reader [CCID Interface] 01 00

Thu Dec 11 08:43:58 2025
 Reader 0: Identiv SCR3500 C Contact Reader [CCID Interface] 01 00
  Event number: 1
  Card state: Card inserted, Shared Mode,
  ATR: 3B D8 18 00 XX XX XX XX XX XX XX XX XX XX XX XX

ATR: 3B D8 18 00 XX XX XX XX XX XX XX XX XX XX XX XX
+ TS = 3B --> Direct Convention
+ T0 = D8, Y(1): 1101, K: 8 (historical bytes)
  TA(1) = 18 --> Fi=372, Di=12, 31 cycles/ETU
    129032 bits/s at 4 MHz, fMax for Fi = 5 MHz => 161290 bits/s
  TC(1) = 00 --> Extra guard time: 0
  TD(1) = 80 --> Y(i+1) = 1000, Protocol T = 0
-----
  TD(2) = 1F --> Y(i+1) = 0001, Protocol T = 15 - Global interface bytes following
-----
  TA(3) = 07 --> Clock stop: not supported - Class accepted by the card: (3G) A 5V B 3V C 1.8V
+ Historical bytes: 80 XX XX XX XX XX XX XX
  Category indicator byte: 80 (compact TLV data object)
    Tag: 3, len: 1 (card service data byte)
      Card service data byte: C1
        - Application selection: by full DF name
        - Application selection: by partial DF name
        - EF.DIR and EF.ATR access services: by GET RECORD(s) command
        - Card without MF
    Tag: 6, len: 4 (pre-issuing data)
      Data: 08 06 92 0F
+ TCK = DF (correct checksum)

Possibly identified card (using /usr/share/pcsc/smartcard_list.txt):
3B D8 18 00 XX XX XX XX XX XX XX XX XX XX XX XX
        US DoD Common Access Card (IDEMIA Cosmo v8) (PKI)

```


## References
https://help.ubuntu.com/community/CommonAccessCard
