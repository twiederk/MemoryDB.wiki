# Requirements
+ mock database (jdbcTemplate) in CategoriesTest
+ load money transfers from file
- read database location from application.properties



# ToDos
- read database location from application.properties
- DoD



# Know-How
- Working with Dates in Kotlin (https://www.baeldung.com/kotlin/dates)
- Reading from a File in Kotlin (https://www.baeldung.com/kotlin/read-file)
- Spring Boot - Different Ways To Pass Application Properties (https://www.logicbig.com/tutorials/spring-framework/spring-boot/different-ways-to-pass-application-properties.html)



# Ideas
- replace testImplementation("com.nhaarman.mockitokotlin2:mockito-kotlin:2.2.0") with testImplementation("org.mockito.kotlin:mockito-kotlin")
- replace content of TestFinanceDB with test data
- add ArchUnit
  - check for package cycles
  - check access of packages form different packages (use slices)
