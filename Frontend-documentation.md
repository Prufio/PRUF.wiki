# Frontend


## OwnershipTransferred - read
|name |type |description
|-----|-----|-----------
|previousOwner|address|
|newOwner|address|
**Add Documentation for the method here**

## ADD_NOTE - read
|name |type |description
|-----|-----|-----------
|_idx|string|
|_reg|string|
|_note|string|
**Add Documentation for the method here**

## CHANGE_DESCRIPTION - read
|name |type |description
|-----|-----|-----------
|_idx|string|
|_reg|string|
|_desc|string|
**Add Documentation for the method here**

## DECREMENT_COUNTDOWN - read
|name |type |description
|-----|-----|-----------
|_idx|string|
|_reg|string|
|_decrementAmount|uint256|
**Add Documentation for the method here**

## FORCE_MOD_RECORD - read
|name |type |description
|-----|-----|-----------
|_idx|string|
|_reg|string|
**Add Documentation for the method here**

## MOD_STATUS - read
|name |type |description
|-----|-----|-----------
|_idx|string|
|_reg|string|
|_stat|uint8|
**Add Documentation for the method here**

## NEW_RECORD - read
|name |type |description
|-----|-----|-----------
|_idx|string|
|_reg|string|
|_desc|string|
|_assetClass|uint16|
|_countDownStart|uint256|
**Add Documentation for the method here**

## TRANSFER_ASSET - read
|name |type |description
|-----|-----|-----------
|_idx|string|
|_oldreg|string|
|_newreg|string|
**Add Documentation for the method here**

## XBALANCE - read
|name |type |description
|-----|-----|-----------
|dest|address|
**Add Documentation for the method here**

## XCOMPARE_REGISTRANT - read
|name |type |description
|-----|-----|-----------
|_idx|string|
|_reg|string|
**Add Documentation for the method here**

## XRETRIEVE_COSTS - read
|name |type |description
|-----|-----|-----------
|_assetClass|uint16|
**Add Documentation for the method here**

## XRETRIEVE_RECORD - read
|name |type |description
|-----|-----|-----------
|_idx|string|
**Add Documentation for the method here**

## ZtransferContractOwnership - read
|name |type |description
|-----|-----|-----------
|newOwner|address|
Transfers ownership of the contract to a new account (`newOwner`). Can only be called by the current owner.

## _ADMIN_LOCK - read
|name |type |description
|-----|-----|-----------
|_idx|string|
**Add Documentation for the method here**

## _ADMIN_UNLOCK - read
|name |type |description
|-----|-----|-----------
|_idx|string|
**Add Documentation for the method here**

## _RESET_FORCEMOD_COUNT - read
|name |type |description
|-----|-----|-----------
|_idx|string|
**Add Documentation for the method here**

## _SET_USERS - read
|name |type |description
|-----|-----|-----------
|_authAddr|address|
|userType|uint8|
|_authorizedAssetClass|uint16|
**Add Documentation for the method here**

## _SET_costs - read
|name |type |description
|-----|-----|-----------
|_assetClass|uint16|
|_newRecord|uint256|
|_modStatus|uint256|
|_transferAsset|uint256|
|_changeDescription|uint256|
|_decrementCountdown|uint256|
|_forceMod|uint256|
|_addNote|uint256|
**Add Documentation for the method here**

## _SET_escrow - read
|name |type |description
|-----|-----|-----------
|_escrow|uint256|
**Add Documentation for the method here**

## _SET_wallet - read
|name |type |description
|-----|-----|-----------
|_addr|address|
**Add Documentation for the method here**

## _WITHDRAW - read
_No parameters_
**Add Documentation for the method here**

## minEscrowAmount - read
_No parameters_
**Add Documentation for the method here**