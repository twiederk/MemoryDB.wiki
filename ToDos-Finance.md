# Requirements
+ mock database (jdbcTemplate) in CategoriesTest
- load sales figures from file
- read database location from application.properties



# ToDos
- open file
- parse each data row to MoneyTransfer
- locate data to read in file
- return list of MoneyTransfer instances (MoneyTransfer)



# Know-How
- Working with Dates in Kotlin (https://www.baeldung.com/kotlin/dates)
- Reading from a File in Kotlin (https://www.baeldung.com/kotlin/read-file)



# Ideas
- replace testImplementation("com.nhaarman.mockitokotlin2:mockito-kotlin:2.2.0") with testImplementation("org.mockito.kotlin:mockito-kotlin")
- replace content of TestFinanceDB with test data
- add ArchUnit
  - check for package cycles
  - check access of packages form different packages (use slices)
