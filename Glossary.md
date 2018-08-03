## Reserved words for contract execution `context`

#### this.now - execution date time upon a method or contract
```
if this.now > expiration_date:
    return False
```

#### this.author - the wallet address of the original contract sender
```
assert sender == this.author, 'You do not have permissions to access this method.'
```

#### caller - the wallet address of whoever / whatever is calling the contract at the current context level. This may be the author (on contract creation), the sender (on method invocation), or another smart contract (on import or chained execution).
