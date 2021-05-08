# Requirements
+ setup project (IntelliJ project, GitHub repository, Zeiterfassung)
+ connect to database
- display ordered list of categories



# ToDos
- convert JdbcAccessTest into spring boot test
  - move code of FinanceApplication to test
  - rename JdbcAccessTest to something proper
- implement connection method
- implement reading categories method
- clean up FinanceApplication
  - remove use of JdbcTemplate in run method
  - move mainWindow to proper class
  - (re)move data class customer
  - replace SpringApplicationBuilder(FinanceApplication::class.java).headless(false).run(*args) with proper Kotlin call
- remove myDatabase and use only data base in test/resources
- remove main.kt



# Know-How
- https://github.com/JetBrains/compose-jb/
- https://github.com/JetBrains/compose-jb/tree/master/examples/imageviewer
- http://ucanaccess.sourceforge.net/site.html#home
- https://www.youtube.com/watch?v=eNzO6dxDw08


# Ideas
- use spring boot
- load sales figures from file
- create mock-up for first screen
