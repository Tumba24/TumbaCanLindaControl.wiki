# Getting Started With Coin Control
This wiki page explains how to get started with the TumbaCanLindaControl coin control feature.  If you haven't already, please take a look at the [security warning](Security-Warning) page before getting started.

## Linda Coin Control Prerequisites
The following prerequisites are required to be installed for LindaCanCoinControl and will not be covered by this wiki.
* Windows 10 64 bit.  (Other 64 bit Windows operating systems may also work)
* Linda wallet v1.0.1.3-g.

## Encrypting You Wallet
TumbaCanLindaControl currently assumes that your wallet is encrypted with a passphrase.  Later versions may or may not have the same assumption.  If your wallet has already been encrypted and requires a passphrase to send coins then you can skip this section.
1. Open Linda-qt.exe
2. Click > Settings > Encrypt Wallet...
3. Provide a password/passphrase to complete the encryption.  **DO NOT FORGET YOUR PASSPHRASE!**

## Create an Address Label/Account
TumbaCanLindaControl will auto coin control one of your addresses as specified by the addresses' label/account in your wallet.  If your address already has a label you can skip this section.
1. Open Linda-qt.exe
2. Click "<- Receive".
3. Double click your current label or place holder to edit it.
![Edit address label/account](https://user-images.githubusercontent.com/37423109/37612058-adc323ce-2b69-11e8-8cc4-40ab9ec417bb.png)
4. Click the blank space bellow your addresses to finish editing.

## Enable Coin Control
This section is a prerequisite to the the next.  If you already have coin control enabled you can skip this section.
1. Open Linda-qt.exe.
2. Click Settings > Options...
3. Click "Display".
4. Check "Display coin control features (experts only!).
5. Click "OK".

## Do Manual Coin Control on "Change" adresses.
TumbaCanLindaControl will auto coin control one label/account and will ignore all other addresses in your wallet.  Because of this, TumbaCanLindaControl will ignore "change" addresses so you will need to manually control these.  These "change" addresses will be used whenever you send less than all of your coins.  Every time you move coins into these addresses you will need to do this manual coin control process.
1. Open Linda-qt.exe.
2. Click the "<- Receive" tab on the left.
3. Right click the address you want to auto coin control.
5. Click "Copy Address".
6. Click the "-> Send" tab on the left.
7. Click "Inputs...".
8. Check for any coins in a "change" address.
![Coin control change](https://user-images.githubusercontent.com/37423109/37612701-8b3651c6-2b6b-11e8-8e9e-d0a3de8c9078.PNG)
* Notice in the screen shot above where the label is "(change)".  If you have coins in an address like this, those coins will not be auto coin controlled.
9. If you don't currently have any coins in a "change" address like the screen shot above then no manual coin control is needed and you can move on to the next section.
10. Check all check boxes next to the address you wish to auto coin control and any check boxes next to "change" addresses that you want to auto coin control.
11. Click "OK".
12. Paste the address you copied earlier into the "Pay to" field.
13. Confirm the "Label" field is auto populated with the label/account that you wish to auto coin control.
14. Copy the "After fee" amount into the "Amount" field.
![Copy after fee amount into amount field](https://user-images.githubusercontent.com/37423109/37613307-4e565592-2b6d-11e8-88ea-f83cb9489b52.png)
15. Click the "-> Send" button in the bottom right corner and not the tab on the left.
16. Wait for 10 confirmations on this new transaction.
17. Start back at step 6 on this section and go through to step 9 again to confirm you no longer need to coin control any coins in a "change" address.
