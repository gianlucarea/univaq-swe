# Eco Toll

Motorway toll management desktop application. Prototype for the *Object Oriented Software Design* exam (2019-2020) at the University of L'Aquila (UnivAQ).

## Tech stack

- Java 9, Maven
- JavaFX
- MySQL

## Getting started

The project lives in `EcoTollFx/`.

1. Create the database in MySQL with the scripts in `EcoTollFx/db/`: run `CreateTable.sql` (it creates `ecoTollDatabase`), then `insert.sql`. `Dump database.sql` is a full dump.
2. Import `EcoTollFx` as a Maven project and run it. The application connects to `jdbc:mysql://localhost:3306/ecotolldatabase`.

## Documentation

- ER and relational schemas: `EcoTollFx/db/`
- Javadoc: `EcoTollFx/javadoc/`

## Authors

- [Gianluca Rea](https://github.com/gianlucarea)
- [Daniele Fossemò](https://github.com/DanieleF198)
- Davide Ricci
