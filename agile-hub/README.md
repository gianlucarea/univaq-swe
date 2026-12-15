# Agile Hub

Sports-centre booking application. Project for *Agile Programming Methodologies* at the University of L'Aquila (UnivAQ).

## About

The application is built for a sports centre with several sports and kinds of pitch. Users can book a pitch for themselves and their friends, and they can also book a sports teacher.

The course was run in sprints, and each sprint produced a working deliverable. The project was delivered as the final exam.

## Tech stack

- Java 17, Maven
- MySQL

## Getting started

### Prerequisites

- JDK 17
- Maven
- MySQL server

### Run

1. Import the project as a Maven project.
2. Import the database into MySQL with `src/main/resources/Testing_DB.sql`.
3. Set your database username and password in `src/main/java/it/univaq/agilehub/utility/Utility.java`.
4. Run the application.

### Test

1. Import the test database into MySQL with `SQL_files/Production_DB.sql`.
2. Set your database username and password in the `readScript()` method of `src/main/java/it/univaq/agilehub/dao/DaoFactory.java`.
3. Run the tests.

## Authors

- [Gianluca Rea](https://github.com/gianlucarea)
- [Francesco Falone](https://github.com/FrancescoFalone01)
- [Antonio Devastatore Ranaldi](https://github.com/Odradek9)
- [Usama Labzouzi](https://github.com/usama-lb)

## License

MIT, see [LICENSE](LICENSE).
