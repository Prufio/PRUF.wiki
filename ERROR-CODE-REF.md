**ERROR CODE REFERENCE SHEET**
-----

**ER:1** 
User not authorized for function. Try authorizing the user's address before executing.

**ER:2**
User not authorized for functionality in selected asset class. If user is authorized, try interacting with an authorized asset class

**ER:3**
No record exists at submitted index.

**ER:4**
Record is locked by contract owner. Only resolvable through adminUnlock().

**ER:5**
Registrant field in transaction does not match registrant at submitted index. Check spelling.

**ER:6**
Locking of an asset by a user other than contract owner is prohibited. Try a value other than 255.

**ER:7**
Asset status at submitted index is currently marked non-transferable. Try changing the asset status before making a transfer.

**ER:8**
New registrant cannot be identical to old registrant. Please check that they do not match and try again.

**ER:9**
Registrant field cannot be empty. Fill out all required fields and try again.

**ER:10**
Record already exists at submitted index. Check index field and try again.

**ER:11**
Submitted index already has a completed note entry. Notes cannot be amended.

**ER:12**
The amount of forced modifications is already zero. 

**ER:13**
User type field must be submitted using one of the following integers: 1(HUMAN), 9(ROBOT), 0(UNAUTHORIZED)

**ER:14**
Insufficient transaction balance. Check that your transaction value is equal to or greater than the cost of the method you are trying to call. Also ensure you are calling within the correct assetClass.

**ER:15**
Cannot decrement more than counter value.