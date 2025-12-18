# Pinode
Pi Network Node Implementations Features

----
## Data structure

- Wallet
  - Menmonic
  - KeyPairs
    - Private Keys
      - Seed (WIF)
      - Phrase
    - Public Keys
      - Md121...
      - Muxed
  - Encoding and Decoding
  - Account
    - ID
    - Sequence
      - Number
      - Time
      - Ledger
    - Balances
      - Asset
      - Balance
      - Issuer
    - History 
      - Transactions
      - Operations
      - Effects
    - Claimables
      - Lockups
        - BalanceId
        - Amount
        - Last Update Ledger
        - Last Update Ledger Time
        - Unlock Date (Date Format)
        - Unlock Time (Timestamp)
        - Sponsor
      - Stakes
- Operations
	- Id
	- Name
	- Parameters 
- Transactions
  - Add Operations
  - Set Account
  - Set Preconditions
  - Set Max Fee
  - Set Fee Base
  - Add Memo
  - Sign (KeyPair, Network)
  - Add to Ledger 
    - SDK-(Horizon.api.endpoint) submit Transaction(tx.xdr)
    - Node-(Container.node.miner) Mine new block (Add Transaction)
- Networks
  - Main
    - decimals: 7
    - assets: (native: pi)
    - operations
  - Test
    - decimals: 5
    - assets: (native:test-pi,alpha... Issuer)
    - operations
  - Test2
- Ledger
  - Id (Sequence)
  - Hash
    - Id
    - Previous
  - Transactions
    - Operations
    - Failed
    - Basefee
  - Scripts
    - Result XDR
    - Fee XDR
    - Effect XDR
    - Encoded XDR
- Nodes
  - Host
  - Miner
  - Port Forwardings
- Protocols
  - web+pi:
  - web+casso:
  - bitcoin:
  - ipfs:
  - ws:
  - ftp:
  - ssh:
  

----
  
## Wallet


### Mnemonics

use Soneso\StellarSDK\SEP\Derivation\HDNode;
use Soneso\StellarSDK\SEP\Derivation\Mnemonic;
 Mnemonic

### KeyPair

### Encoded & Decoding 

### Account 

----
## Operations

- OP_1
	- ID: CREATE_ACCOUNT 
	- Name:	creatAccountOperation($body)
	
- OP_2
	- ID: PAYMENT 
	- Name:	paymentOperation($body)
	
- OP_3
	- ID: PATH_PAYMENT_STRICT_RECEIVE 
	- Name:	pathPaymentStrictReceiveOperation($body)
	
- OP_4
	- ID: MANAGE_SELL_OFFER 
	- Name:	manageSellOfferOperation($body)
	
- OP_5
	- ID: CREATE_PASSIVE_SELL_OFFER 
	- Name:	createPassiveSellOfferOperation($body)
	
- OP_6
	- ID: SET_OPTIONS 
	- Name:	setOptionsOperation($body)
	
- OP_7
	- ID: CHANGE_TRUST 
	- Name:	changeTrustOperation($body)
	
- OP_8
	- ID: ALLOW_TRUST 
	- Name:	allowTrustOperation($body)
	
- OP_9
	- ID: ACCOUNT_MERGE 
	- Name:	accountMerge($body)
	
- OP_10
	- ID: MANAGE_DATA 
	- Name:	manageData($body)
	
- OP_11
	- ID: BUMP_SEQUENCE 
	- Name:	bumpSequence($body)
	
- OP_12
	- ID: MANAGE_BUY_OFFER 
	- Name:	manageBuyOfferOperation($body)
	
- OP_13
	- ID: PATH_PAYMENT_STRICT_SEND 
	- Name:	pathPaymentStrictSendOperation($body)
	
- OP_14
	- ID: CREATE_CLAIMABLE_BALANCE 
	- Name:	createClaimableBalance($body)
	
- OP_15
	- ID: CLAIM_CLAIMABLE_BALANCE 
	- Name:	claimClaimableClaimableBalance($body)
	
- OP_16
	- ID: BEGIN_SPONSORING_FUTURE_RESERVES 
	- Name:	beginSponsoringFutureReserves($body)
	
- OP_17
	- ID: END_SPONSORING_FUTURE_RESERVES 
	- Name:	new EndSponsoringFutureReservesOperation()
	
- OP_18
	- ID: REVOKE_SPONSORSHIP 
	- Name:	revokeSponsorship($body)
	
- OP_19
	- ID: CLAWBACK 
	- Name:	clawback($body)
	
- OP_20
	- ID: CLAWBACK_CLAIMABLE_BALANCE 
	- Name:	clawbackClaimableBalance($body)
	
- OP_21
	- ID: SET_TRUST_LINE_FLAGS 
	- Name:	setTrustlineFlags($body)
	
- OP_22
	- ID: LIQUIDITY_POOL_DEPOSIT 
	- Name:	liquidityPoolDeposit($body)
	
- OP_23
	- ID: LIQUIDITY_POOL_WITHDRAW 
	- Name:	liquidityPoolWithdraw($body)
	
- OP_24
	- ID: INVOKE_HOST_FUNCTION 
	- Name:	invokeHostFunction($body)

----
## Transactions 

----
## Networks

----
## Ledger 

----
## Nodes

----
## Protocols
