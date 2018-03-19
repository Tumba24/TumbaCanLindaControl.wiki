# Common Errors and Solutions
This wiki page will document some of the common errors you might see and what you can do to fix them.
1. Can't connect to Linda wallet:
![Can't connect to linda wallet error](https://user-images.githubusercontent.com/37423109/37620933-39db58d6-2b83-11e8-9a37-173ccbcc6b3a.PNG)
* Problem: TumbaCanLindaControl wasn't able to connect to your Linda wallet.
* Solutions:
  1. Make sure your Linda wallet is running and that you started it with the StartLinda.bat script.
  2. Make sure your StartLinda.bat file has these matching parameters: -rpcallowip=127.0.0.1 -rpcport=33821
2. Wallet authorization failed:
![Wallet authorization failed](https://user-images.githubusercontent.com/37423109/37620966-4c550854-2b83-11e8-8017-b3837b8a378f.PNG)
* Problem: TumbaCanLindaControl was able to connect to your wallet but the rpcUser and or rpcPassword was incorrect.
* Solution: Make sure the -rpcuser and -rpcpassword parameters in StartLinda.bat match the second and third parameters in the StartCoinControl.bat file.
3. Wrong wallet passphrase:
![Wrong wallet passphrase](https://user-images.githubusercontent.com/37423109/37620988-5bf9a152-2b83-11e8-86c4-74a07f4bce91.PNG)
* Problem: You were able to connect and authenticate with your Linda wallet but the wallet passphrase you provided was incorrect.
* Solution: Restart StartCoinControl.bat and type your wallet's passphrase (used to encrypt your wallet) followed by enter.