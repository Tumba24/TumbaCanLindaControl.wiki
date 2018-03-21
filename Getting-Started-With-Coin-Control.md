# Getting Started With Coin Control
This wiki page explains how to get started with the TumbaCanLindaControl's auto coin control feature.  If you haven't already, please take a look at the [security warning](Security-Warning) page before getting started.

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

## Download and Extract the Latest Release
1. Got to https://github.com/Tumba24/TumbaCanLindaControl/releases.
2. Download the TumbaCanLindaControl_*-win10-x64.zip file for the latest Windows 10 release.
3. Copy the .zip file to the same folder as your Linda-qt.exe file.
4. Right click the .zip file next to Linda-qt.exe.
5. Click "Extract all...".
6. Click "Extract".
7. Confirm your Linda-qt.exe folder contents looks like this: (Your path to this folder will be different and that's OK.)
![Linda-qt.exe folder](https://user-images.githubusercontent.com/37423109/37614576-b3495014-2b70-11e8-99c5-3bf77f23c03f.png)
8. You can delete the .zip file that you copied over now that it has been extracted.

## Edit Win10 Bat Scripts
1. Go into the TumbaCanLindaControl_* folder that you extracted.
2. Go into the Scripts\Win10 folder.
3. Rename the StartCoinControl_build.bat file to "StartCoinControl.bat".
4. Rename the StartLinda_build.bat file to "StartLinda.bat".
* Doing steps 3 and 4 insures that if you update to a newer version of TumbaCanLindaControl in the future that you don't loose your changes to these files.
5. Open StartLinda.bat with notepad for editing.
* StartLinda.bat should look like this:
```
@echo off
start ..\..\..\Linda-qt.exe -server=1 -rpcuser=user -rpcpassword=password -rpcallowip=127.0.0.1 -rpcport=33821
```
6. Change -rpcuser to a user name that you define.  For example purposes I'll change mine to "testUser".
7. Change -rpcpassword to a password that you define.  For example purposes I'll change mine to "testUserPass".
* StartLinda.bat should look like this: (except for with your -rpcuser and -rpcpassword)
```
@echo off
start ..\..\..\Linda-qt.exe -server=1 -rpcuser=testUser -rpcpassword=testUserPass -rpcallowip=127.0.0.1 -rpcport=33821
```
8. Save changes and close StartLinda.bat.
9. Open StartCoinControl.bat with notepad for editing.
* StartCoinControl.bat should look like this:
```
@echo off
..\..\TumbaCanLindaControl.exe coincontrol user password addressLabel 60000
pause
```
10. Change "user" to the -rpcUser you defined in step 6.
11. Change "password" to the -rpcPassword you defined in step 7.
12. Change "addressLabel" to the label of the Linda address that you want to auto coin control.  For example purposes I'll change mine to "TumbaAddr1".
* StartCoinControl.bat should look like this: (except for with your user, password, and address label)
* Optional: The "60000" parameter is used to control how frequently the coin control service runs in milliseconds.  The default 60000 is equivalent to 1 minute.
```
@echo off
..\..\TumbaCanLindaControl.exe coincontrol testUser testUserPass TumbaAddr1 60000
pause
```
13. Save changes and close StartCoinControl.bat
## Starting Auto Coin Control
1. If you're already running the Linda wallet you need to close it first so we can start it with the StartLinda.bat file.  Use TaskManager after closing your Linda wallet and confirm the process has ended.
2. Double click StartLinda.bat to start your Linda wallet.
3. Wait for your Linda wallet to fully start.
4. Double click StartCoinControl.bat.
5. Enter your Linda wallet's passphrase when prompted.
6. Press enter.
7. If you don't see any errors you are now auto coin controlling!
8. If you did get errors, please see [common errors and solutions](Common-Errors-And-Solutions).

## So you're auto coin controlling... What is happening and what you can expect to happen next.
Now I will describe how TumbaCanLindaControl works and what phases it will go through while it's running.
1. Start up.
![Start up](https://user-images.githubusercontent.com/37423109/37616912-039e5946-2b77-11e8-888e-032eb3975601.PNG)
* If TumbaCanLindaControl started correctly and you provided the correct wallet passphrase you should see something similar to the screen shot above.
* The first line tells you the version of TumbaCanLindaContorl that you are running.
* After the first break, you see your passphrase prompt followed by some startup checks.
* After the second break, you see your first coin control status report.  Yours will look different than mine.  My status report in the screen shot above is reporting that I have one unspent transaction (no coin control needed) and that I still have to wait 23 hours and 37 minutes before my coins mature and start staking.
2. Transition from waiting for coins to mature to staking.
![Mature to staking](https://user-images.githubusercontent.com/37423109/37617463-d1533180-2b78-11e8-8646-c5e5a33e45f4.PNG)
* The first and second report above show that I'm not yet staking and how much time is left before staking starts.
* The third report shows that I've started staking and that my expected time to earn a reward is 11 hours.
3. Transition form staking to waiting for a stake reward to mature.
![staking to waiting for stake to mature](https://user-images.githubusercontent.com/37423109/37617040-78c8d4b2-2b77-11e8-87f5-442af92ec76d.PNG)
* The first report shows that I'm still staking.
* The second report shows that I've generated a stake reward but it hasn't matured yet.
4. Transition from waiting for a stake to mature to auto coin control to waiting for confirmations.
![auto coin control](https://user-images.githubusercontent.com/37423109/37617073-95899abe-2b77-11e8-804c-6f844c879356.PNG)
* The first report shows that I'm still waiting for my stake reward to mature.
* The second report shows that an auto coin control transaction was sent.
* The third report shows that I'm waiting for confirmations on my auto coin control transaction.
5. Transition from waiting for confirmations to waiting for coins to mature.
![waiting for confirmations to waiting for coins to mature](https://user-images.githubusercontent.com/37423109/37617086-9f3c6a32-2b77-11e8-93bc-0754a07ea8f0.PNG)
* The first report shows that I'm still waiting for confirmations on my auto coin control transaction.
* The second report shows that I'm not staking and how long my auto coin control transaction has left before it's mature again.
6. Waiting for a payment to yourself.
![Waiting for a payment](https://user-images.githubusercontent.com/37423109/37617093-a6417b88-2b77-11e8-847e-e6608a60c8d8.PNG)
* You may see this if the label/account specified in your StartCoinControl.bat file doesn't exist or if there are no coins in the associated address.
* You may also see this right after an auto coin control transaction is sent while you are waiting for your wallet to recognize the auto coin control transaction as unspent funds.  When this happens, the very next report should recognize the transaction and show you the number of confirmations.

