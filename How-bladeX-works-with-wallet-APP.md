bladeX is a hardware wallet. 

The general process to make bladeX work with your wallet is

### 1. Init the device. 
Set PIN code of device and enroll the fingerprint.

### 2. Init the wallet function. 
Generate the seed and Mnemonic Phrase. Make the Mnemonic Phrase exam.

### 3.Get cryptocurrency address.
Set derive path and the address from bladeX.

### 4.Sign Transaction
Send the transaction data to bladeX, confirm the infomation on the EINK then make user authentication by fingerprint or 
PIN.

### 5.Format and import  Mnemonic Phrase
Function just in case.

The code in SDK will orgnise the BLE command sent to bladeX to implement functions above and get the response from bladeX back. Developers could use API provided.
[https://github.com/extropiescom/bladeX/wiki/bladeX-APIs](https://github.com/extropiescom/bladeX/wiki/bladeX-APIs)
