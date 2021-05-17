# Requirements
## Business
- display imported data as text only

## Technical
+ add ArchUnit
  + check for package cycles
  + check access of packages form different packages (use slices)
+ create own banner
+ replace testImplementation("com.nhaarman.mockitokotlin2:mockito-kotlin:2.2.0") with testImplementation("org.mockito.kotlin:mockito-kotlin:3.2.0")
+ create mock-up for first screen



# ToDos
- rename MoneyTransfer in MoneyTransferRaw
- create MoneyTransfer containing data which is finally stored in database
  - check ms access database
  - valuta date
  - sourceId
  - reason for transfer
  - amount
  - currency? (always EUR)
  - comment
  - category 
- support state (new, exist)
- fix display of state, valuta, source, amount with currency, comment and category
- read money transfers from real file



# Know-How



# Ideas
- display even and odd rows of money transfers in different colors

