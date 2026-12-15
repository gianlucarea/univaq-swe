# SOSE Android Application

Android app to search, rate and review films and TV series. Project for *Service Oriented Software Engineering* (SOSE) at the University of L'Aquila (UnivAQ).

## About

The Android app interacts with the servers of the [SOSE_Project](https://github.com/federix98/SOSE_Project) repository. The app is built with Android Studio, and the servers run on Apache Tomcat.

## Tech stack

- Android (Gradle, min SDK 23, target SDK 32)
- Java services from SOSE_Project on Apache Tomcat 8.5.81
- Nginx
- [IMDb API](https://imdb-api.com/)

## Getting started

### Prerequisites

For the servers (SOSE_Project):

- Apache Tomcat (tested with 8.5.81)
- Java, with `JAVA_HOME` set
- Eclipse IDE for Enterprise Java Developers
- Nginx

For the app:

- Android Studio

### Run the servers

1. Get a free API key at <https://imdb-api.com/>.
2. Clone the server repository:

   ```sh
   git clone https://github.com/federix98/SOSE_Project.git
   ```

3. Enter your API key in `FilmSearchProsumer/src/main/java/it/univaq/disim/sose/search/SearchImpl.java`:

   ```java
   private String API_KEY = "ENTER YOUR API";
   ```

   and in `FilmDetailsProsumer/src/main/java/it/univaq/disim/sose/filmdetails/data/IMDBRestClient.java`:

   ```java
   private static final String APIKey = "ENTER YOUR API";
   ```

4. In Eclipse, create a new Tomcat instance and run all the services: `AuthService`, `FilmDetailsProsumer`, `FilmDetailsAggregator`, `FilmSearchProsumer`, `RatingUpdaterRESTService`, `ReviewDataService` and `ReviewEditorProsumer`.

### Run the app

1. Import this project in Android Studio.
2. Set up an Android emulator (5.0", 1080x1920, xxhdpi).
3. Run the app.

## Usage

Search for films and TV series and open a result to see its details: the film metadata, the average ratings, the global summary score and the reviews. You can also sign up, sign in, rate a title and write a review.

## Authors

- [Gianluca Rea](https://github.com/gianlucarea)
- [Scholastiqueuwizeyimana](https://github.com/Scholastiqueuwizeyimana)
- [alessandrodimatteo97](https://github.com/alessandrodimatteo97)
- [federix98](https://github.com/federix98)
