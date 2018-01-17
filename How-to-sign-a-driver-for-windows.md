Before you try to create your own driver, you may try the tool [zadig](http://zadig.akeo.ie/) which can install generic USB drivers, such as WinUSB, libusb-win32/libusb0.sys or libusbK, to help you access USB devices.

## Overview
1. Obtaining a driver signing certificate from GoDaddy (or Globalsign Verisign)
   1. generate a Certificate Signing Request (CSR) and private key
   2. download certificate file (.spc)
2. Generate pvk file, pfx file and cer file
3. Use signtool to sign the driver


## Use OpenSSL to generate CSR
### Install OpenSSL (Windows)
1. download openssl
2. save a copy of [openssl configuration file](http://img4.wsimg.com/support/guides/ssl/16451/openssl.cnf)
3. set openssl to use the configuration file
```
set OPENSSL_CONF=c:\tools\openssl.cnf
```
Reference - https://www.godaddy.com/help/openssl-generate-csr-for-code-or-driver-signing-certificate-7282
### Generate a Certificate Signing Request (CSR)
```
openssl
req -out CSR.csr -new -newkey rsa:2048 -nodes -keyout private.key
```
OpenSSL creates your certificate signing request (CSR.csr) in the directory where you installed the application. You'll need to locate it and open it in a text editor to complete the request for your code signing certificate.

## Combine private key and code signing certificate files to PFX file

### Generate pvk file
Use [a pvk tool](http://products.secureserver.net/forms/pvk.zip) to convert private key file to pvk file
```
pvk -in private.key -topvk -out key.pvk
```

### Create PFX file
Reference - https://www.godaddy.com/help/installing-a-code-signing-certificate-in-windows-2698

### Export cer file from spc file
Open spc file and export a cer file

## Convert inf file to cat file
```
Inf2Cat.exe /v /driver:.  /os:XP_X86,XP_X64,Vista_X86,Vista_X64,7_X86,7_X64,10_X86,10_X64
```

## Signing cat file
```
signtool.exe sign /v /ac {seeed.cer} /f {seeed.pfx} /p {password} /t http://tsa.starfieldtech.com {driver.cat}
```

Reference:
[1] http://www.davidegrayson.com/signing
[2] https://github.com/pbatard/libwdi/wiki/Signed-Driver-Walkthrough