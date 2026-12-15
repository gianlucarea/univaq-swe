# Aule Web

Classroom timetable management web application. Project for *Advanced Web Development* at the University of L'Aquila (UnivAQ).

## About

The application manages classroom time slots. It exposes a REST API and stores its data in a SQL database. The project was delivered as the final exam.

## Tech stack

- Java (JAX-RS), Maven, WAR packaging on Apache Tomcat
- MySQL (suggested)
- HTML5, CSS, jQuery on the frontend
- jasypt to encrypt user passwords

## Getting started

### Prerequisites

- JDK 14 or newer
- Apache Tomcat
- A DBMS server such as XAMPP or MAMP (MySQL is suggested)

### Run

1. Set up the database with the scripts in `setup_files/` (`Init.sql` and the sample CSV files).
2. Deploy the project on Tomcat.
3. Test the API with any HTTP client, for example Postman or Insomnia.

## Authors

- [Gianluca Rea](https://github.com/gianlucarea)
- [Agostino D'Agostino](https://github.com/Ago95Dev)

## License

MIT, see [LICENSE](LICENSE).
