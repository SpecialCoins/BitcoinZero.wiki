
[DownloadWallet](https://github.com/SpecialCoins/BitcoinZero/releases/)

**## Collateral 100K BZX.**

It is recommended to create a text document, where we can paste the values ​​that we will need to later create our mastrenode line.

### STEP 1
### A:
### Create new address:

Your collateral address is where you will store your 100000 BZX.
You can create the collateral address in two ways: using the Receive tab or in the Debug Window.
-Receive tab:
Click the Receive tab. Enter a label for your collateral address in the Label field and click Request Payment.
You can name the address, we will call it MN1

![](https://i.imgur.com/HNFE5MR.png)

-Debug window:
Go to Help > Debug Window > Console and type:
getnewaddress

![](https://i.imgur.com/UkvLA9j.png)

### B:
### Create owner address and reward payout address:

example:
ownerAddress
XQP2odHoYGDUo33y5bxxjM6ipYqDnB8DE3

payoutAddress
XMqfRDgCxRwVHnXoL95ddB3L57n7AQ2Nza

![](https://i.imgur.com/CmMWMiS.png)

### STEP 2
### Send funds:

In single transaction, send exactly 100000 BZX into the masternode collateral

![](https://i.imgur.com/z3Q6n3H.png)

### STEP 3
### Get outputs:

execute this command in the Debug Console:
evomasternode outputs

result:
{
  "9c87009327a606f1c916f41dfd1502c8954b2821986ed2ff83d9d321251364ef": "1"
}

![](https://i.imgur.com/wcM3mD3.png?1)

example:
9c87009327a606f1c916f41dfd1502c8954b2821986ed2ff83d9d321251364ef <-- this is collateralHash
1 <-- this is index number

### STEP 4
### Create Publickey & Secretkey:

Go to Help > Debug Window > Console and type in:
bls generate

![](https://i.imgur.com/dbCVnB9.png)

The output will be similar to this:
  "secret": "10874296f0e680a469869a7bf0247ffa0a9d4e343662d71b39485fc5c97a807f",
  "public": "881e2f24abd7010fb5a731619534057c31acc604c86e2fb6e42becf0a24859d7ad7ffdb3c8ab985147cf69634b3abfec"  
example:
10874296f0e680a469869a7bf0247ffa0a9d4e343662d71b39485fc5c97a807f <-- use este para BZX.conf in step 6
881e2f24abd7010fb5a731619534057c31acc604c86e2fb6e42becf0a24859d7ad7ffdb3c8ab985147cf69634b3abfec <-- use this one for protx command in step 5e

### STEP 5
### Protx command explained:

protx register collateralHash collateralIndex ipAndPort ownerAddress operatorPubKey votingAddress operatorReward feeSourceAddress

a: collateralHash - hash from evomasternode outputs from step 3
example:
9c87009327a606f1c916f41dfd1502c8954b2821986ed2ff83d9d321251364ef

b: collateralIndex - index number from evomasternode outputs from step 3
example:
1

c: ipAndPort - freely chosen random IP:PORT
example:
1.2.3.4:29301

## Imortant: never use same ip:port that are already on list 
it may make the tx, but mn will not ever come online.

d: ownerAddress - proof that you own the node, any address from your wallet.dat, do no use thi address to anyother purpose
example:
XQP2odHoYGDUo33y5bxxjM6ipYqDnB8DE3

e: operatorPubKey - Publickey from step 4
example:
881e2f24abd7010fb5a731619534057c31acc604c86e2fb6e42becf0a24859d7ad7ffdb3c8ab985147cf69634b3abfec

f: votingAddress - leave this empty with ""
example:
""

g: operatorReward - leave this empty with 0
example:
0

h: payoutAddress
This is the address where masternode payments will go.
exapmle:
XMqfRDgCxRwVHnXoL95ddB3L57n7AQ2Nza


i: feeSourceAddress - Address that cointais enough coins for transaction fee
example: 
XMqfRDgCxRwVHnXoL95ddB3L57n7AQ2Nza

**## "Important"** make sure you send some funds to feeSourceAddress, in order for your masternode to work, you need to pay the rewards network fees.

### STEP 6
### Create MN line:

We copy and paste in our text document the values ​​that we have obtained during the process.
Each value that we paste will be separated from the next by a space.
The order is as follows:

collateralHash collateralIndex ipAndPort ownerAddress operatorPubKey votingAddress operatorReward payoutAddress feeSourceAddress
Replace IP:PORT with random values that have not been yet used.

example:
9c87009327a606f1c916f41dfd1502c8954b2821986ed2ff83d9d321251364ef IP:PORT XQP2odHoYGDUo33y5bxxjM6ipYqDnB8DE3 881e2f24abd7010fb5a731619534057c31acc604c86e2fb6e42becf0a24859d7ad7ffdb3c8ab985147cf69634b3abfec "" 0 XMqfRDgCxRwVHnXoL95ddB3L57n7AQ2Nza XMqfRDgCxRwVHnXoL95ddB3L57n7AQ2Nza

![](https://i.imgur.com/WYBQ0Rq.png)

### Step 7
### Registering your masternode:

If your wallet is encrypted, you must unlock it before doing this step.
Type in the console walletpassphrase password 9999 and press enter, now your wallet is unlocked.

Once you have done all the above, you can now register your masternode with the following command:
protx register copy and paste the Masternode line

![](https://i.imgur.com/moFDaw5.png)

example:
protx register 9c87009327a606f1c916f41dfd1502c8954b2821986ed2ff83d9d321251364ef 1 1.2.3.4:29301 XQP2odHoYGDUo33y5bxxjM6ipYqDnB8DE3 881e2f24abd7010fb5a731619534057c31acc604c86e2fb6e42becf0a24859d7ad7ffdb3c8ab985147cf69634b3abfec "" 0 XMqfRDgCxRwVHnXoL95ddB3L57n7AQ2Nza XMqfRDgCxRwVHnXoL95ddB3L57n7AQ2Nza

If everything went well, you will see something similar to this

![](https://i.imgur.com/aLhV6Bv.png)

Once the transaction is confirmated, the node you should appear in the masternodes tab

![](https://i.imgur.com/INHbxS5.png)

![](https://i.imgur.com/ZtdG6HY.png)   _The Bitcoin Zero Team_
