# NEW_RECORD
Creates at IDX: Secret, Description, AssetClass, sets countDownStart, countDown to countdownStart

Paid Function

User Only

REG[IDX] == 0 (record is empty)

REG must have a secret (_reg =! "")

Sets Registrar and lastRegistrar


# MOD_STATUS
Changes STATUS at IDX

Paid Function

Robot or User

REG[IDX] != 0 (Record must exist)

REG[IDX] ==  _reg  (records must match)

STATUS[IDX] != 255 (record not locked)

new _status != 255 (user cannot lock record)

Updates registrar

# CHANGE_DESCRIPTION
Changes DESCRIPTION at IDX

Paid Function

Robot or User

REG[IDX] != 0 (Record must exist)

REG[IDX] ==  _reg  (records must match)

STATUS[IDX] != 255 (record not locked)

Updates registrar

# ADD_NOTE
Adds Note at IDX (cannot be altered)

Paid Function

User only

REG[IDX] != 0 (Record must exist)

REG[IDX] ==  _reg  (records must match)

STATUS[IDX] != 255 (record not locked)

NOTE[IDX] must be empty

Updates registrar 


# TRANSFER_ASSET
Changes REG[IDX] to newREG[IDX]

Paid Function

Robot or User

REG[IDX] != 0 (Record must exist)

REG[IDX] ==  _reg  (records must match)

STATUS[IDX] != 255 (record not locked)

STATUS[IDX] is 0 or 1 (transferrable status)

_newreg is not blank

_newreg is not the same as _oldreg

Updates registrar 

# FORCE_MOD_REGISTRANT
Changes REG[IDX] to newREG[IDX] -- 
Increments forceModCount up to 255 then stays 255

Paid Function

User Only 

REG[IDX] != 0 (Record must exist)

STATUS[IDX] != 255 (record not locked)

STATUS[IDX] is 0 or 1 (transferrable status)

_newreg is not blank

_newreg is not the same as _oldreg

Updates registrar 



# ADMIN_LOCK
Changes STATUS[IDX] to 255 (locked)

onlyOwner

REG[IDX] != 0 (Record must exist)

STATUS[IDX] != 255 (record not locked)

Updates registrar 

# ADMIN_UNLOCK
Changes STATUS[IDX] to 2 (locked)

onlyOwner

REG[IDX] != 0 (Record must exist)

STATUS[IDX] == 255 (record locked)

Updates registrar 

# RESET_FORCEMOD_COUNT
sets forceModCount[IDX] to 0

onlyOwner

REG[IDX] != 0 (Record must exist)

STATUS[IDX] != 255 (record not locked)

forceModCount[IDX] != 0 

Updates registrar 

# SET_USERS 
maps addresses to usertypes and authorized asset class

onlyOwner

Specified usertype must be 1(USER), 9(ROBOT), or 0(NOT AUTHORIZED)


# SET_WALLET 
Sets payment wallet for contract

onlyOwner


# SET_COST
Sets cost units in Wei

onlyOwner


# SET_ESCROW
Sets escrow deposit in Wei

onlyOwner


# WITHDRAW
Returns any balance to calling address

Caller must be User, Robot, or Wallet address

# transferContractOwnership
Sets a new _owner in Ownable

onlyOwner


## -----------------READ ONLY FUNCTIONS------------------

# COMPARE_REGISTRANT
compares hash of string given to stored hash REG[IDX]

Caller must be User, Robot, or owner address


# RETRIEVE_RECORD
No access restrictions (public)
Retrieves all 10 fields from database[IDX]


# BALANCE
Returns any balance in contract for address 'dest'

Caller must be User, Robot, or owner address

# RETRIEVE COST
Returns costs for any assetClass

Caller must be User, Robot, or owner address



## -----------------REGISTRAR TRACKING-----------------

Updating of Registrar in function lastRegistrar

LAST REGISTRAR           REGISTRAR

H(human)1                   H1                         initial state

H1     <---------------     H2         -<              user2 updates record

H2     <---------------     R(robot)1  -<              robot1 updates record

H2     <---------------     R2         -<              robot2 updates record

H2     <---------------     H3         -<              user3 updates record

H3     <---------------     H4         -<              user4 updates record

H3     <---------------     H4         -<              user4 updates record again

Robots never overwrite Last Registrar. 

Consecutive transactions by the same user do not overwrite lastRegistrar