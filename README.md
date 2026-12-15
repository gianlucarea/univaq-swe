# UnivAQ Software Engineering

> Eleven software engineering projects from my bachelor's degree in Computer Science and my master's degree in Advanced Software Engineering at the **University of L'Aquila (UnivAQ)**. Web backends, enterprise Java, business processes, self-adaptive systems, model-driven engineering and a mobile app, each with its original commit history.

## Projects at a glance

### Master's degree: Advanced Software Engineering

| Project | Course | What it does | Stack |
| --- | --- | --- | --- |
| [**agile-hub**](agile-hub) | Agile Programming Methodologies | Booking system for a sports centre: pitches, friends and sports teachers. Built sprint by sprint. | Java 17, Maven, MySQL |
| [**aule-web**](aule-web) | Advanced Web Development | Classroom timetable management through a REST API and a web frontend. | Java, JAX-RS, Tomcat, MySQL, jQuery |
| [**autonomous-cwspace**](autonomous-cwspace) | Software Engineering for Autonomous Systems | Self-adaptive coworking space that monitors energy use, detects anomalies and adapts through a MAPE-K feedback loop. | Java, Spring Boot, Node.js, MQTT, InfluxDB, Docker |
| [**business-process-development**](business-process-development) | Business Process Development | Choreography between six services to register a new farm, orchestrated with Camunda. | Java, Camunda, BPMN, Tomcat |
| [**qd-museum**](qd-museum) | Software Architecture | Ticketing and queue management for a museum, with a simulation of visitor art preferences. | Laravel, Python |
| [**sose-android-application**](sose-android-application) | Service Oriented Software Engineering | Android app to search, rate and review films, backed by seven web services. | Android, Java, Tomcat |
| [**unimodel**](unimodel) | Model Driven Engineering | Four homework assignments that model a university, from metamodels to editors. | MPS, EMF, OCL, ATL, Acceleo, Xtext, Sirius |

### Bachelor's degree: Computer Science

| Project | Course | What it does | Stack |
| --- | --- | --- | --- |
| [**dgd-comics**](dgd-comics) | Web Technologies | Comics e-commerce with seller, admin and blog areas. Backend only. | Laravel, MySQL |
| [**eco-toll**](eco-toll) | Object Oriented Software Design | Motorway toll management desktop application. | Java 9, JavaFX, MySQL |
| [**pollweb**](pollweb) | Web Engineering | Survey web application with encrypted user passwords. | Java Servlets, MySQL, jasypt |
| [**quack-the-duck**](quack-the-duck) | Software Engineering | Document sharing platform where uploads and reviews earn points. | Laravel, Vue, MySQL |

## Browse by topic

| If you are looking for... | Start here |
| --- | --- |
| Web backends and REST APIs | [aule-web](aule-web), [quack-the-duck](quack-the-duck), [dgd-comics](dgd-comics), [pollweb](pollweb), [qd-museum](qd-museum) |
| Distributed and self-adaptive systems | [autonomous-cwspace](autonomous-cwspace) |
| Docker, MQTT and time-series monitoring | [autonomous-cwspace](autonomous-cwspace) |
| Java applications with a database | [agile-hub](agile-hub), [eco-toll](eco-toll), [pollweb](pollweb) |
| Business processes and service orchestration | [business-process-development](business-process-development), [sose-android-application](sose-android-application) |
| Model-driven engineering | [unimodel](unimodel) |
| Mobile | [sose-android-application](sose-android-application) |
| Database design and ER schemas | [dgd-comics](dgd-comics), [eco-toll](eco-toll), [pollweb](pollweb) |

## Repository layout

Each project is a self-contained folder with its own README, which explains what it is, how to set it up and who built it.

```text
univaq-swe/
├── agile-hub/
├── aule-web/
├── autonomous-cwspace/
├── business-process-development/
├── dgd-comics/
├── eco-toll/
├── pollweb/
├── qd-museum/
├── quack-the-duck/
├── sose-android-application/
└── unimodel/
```

## Running the projects

These are course projects, kept as they were delivered. They target the tools of the time (for example Java 9 to 17, Tomcat 8.5 and older Laravel versions), so expect to install matching versions. The setup steps are in each project README. [autonomous-cwspace](autonomous-cwspace) is the easiest to try: it runs with `docker-compose up -d`.

## History

Every project keeps its full commit history, including the original authors and dates. The projects used to live in separate repositories, and each one was rewritten into its own folder when they were merged, so the commit hashes differ from the old repositories.

```sh
git log --oneline -- agile-hub/    # history of one project
git shortlog -sn -- qd-museum/     # who worked on it
```

`git log --follow` does not cross the move into a folder. To see the history of a single file, use `git log -- <project>/<path>`.

## Collaborators

Most of these projects are group work, except [autonomous-cwspace](autonomous-cwspace), which is individual. Thanks to everyone I built them with: Francesco Falone ([@FrancescoFalone01](https://github.com/FrancescoFalone01)), Antonio Devastatore Ranaldi ([@Odradek9](https://github.com/Odradek9)), Usama Labzouzi ([@usama-lb](https://github.com/usama-lb)), Agostino D'Agostino ([@Ago95Dev](https://github.com/Ago95Dev)), Michele Intrevado ([@micheleintrevado](https://github.com/micheleintrevado)), Daniele Fossemò ([@DanieleF198](https://github.com/DanieleF198)), Fabio Capitanio ([@Capantonio](https://github.com/Capantonio)), Pietro Ciammaricone ([@Nazgot](https://github.com/Nazgot)), Davide Ricci, Alessandro D'Orazio, and the SOSE team ([@Scholastiqueuwizeyimana](https://github.com/Scholastiqueuwizeyimana), [@alessandrodimatteo97](https://github.com/alessandrodimatteo97), [@federix98](https://github.com/federix98)). Each project README lists who worked on it.

## License

The projects with a `LICENSE` file ([agile-hub](agile-hub/LICENSE), [aule-web](aule-web/LICENSE), [autonomous-cwspace](autonomous-cwspace/LICENSE), [business-process-development](business-process-development/LICENSE), [qd-museum](qd-museum/LICENSE) and [unimodel](unimodel/LICENSE)) are released under the MIT License. The others do not declare a license.
