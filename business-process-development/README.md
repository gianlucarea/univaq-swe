# Business Process Development

Camunda choreography for the registration of a new farm. Project for *Business Process Development* at the University of L'Aquila (UnivAQ).

## About

The project is a Camunda application with its logic implemented in Java. It simulates a message exchange, modelled as a choreography, between the entities involved in registering a new farm. The project was delivered as the final exam.

## Tech stack

- Java, Maven
- Camunda (BPMN)
- Apache Tomcat 8.5.12

## Getting started

### Prerequisites

- Apache Tomcat 8.5.12
- Camunda Modeler
- Eclipse Neon 4.6.3

### Install

1. Import all the folders as Maven projects.
2. Run Maven clean and update on all projects.
3. Run Maven build on `LocalHealthcareCompany`, `RegistryOffice`, `User` and `Veterinary`.
4. Define the server and add the Municipality and Veterinary Regional Register JARs with *Add and Remove* in Eclipse.
5. Change the server ports:
    - Tomcat admin port: 6005
    - HTTP/1.1: 6060
    - AJP/1.3: 6009

### Run

1. Run `LocalHealthcareCompany`, `RegistryOffice`, `User` and `Veterinary` as Java applications.
2. Open `User/User/src/main/resources/User.bpmn` in Camunda Modeler.
3. Set the Camunda Modeler deploy port to 7060 and deploy.
4. Start an instance in Camunda Modeler.
5. Check the process in the Camunda dashboard.

## Authors

- [Gianluca Rea](https://github.com/gianlucarea)
- [Michele Intrevado](https://github.com/micheleintrevado)

## License

MIT, see [LICENSE](LICENSE).
