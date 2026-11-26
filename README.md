# Remote Container Management

A Java desktop application that a marine logistics company and its clients use to manage shipping containers and the journeys that carry them.

The **company** registers clients and containers, plans journeys between ports, and tracks each container's position and condition (temperature, humidity and pressure) while it travels. **Clients** log in to book containers on a journey, follow their shipments, read a container's sensor history, and share their shipment information with other clients.

It is built with Java Swing using the Model-View-Controller pattern. Data is stored in local JSON files.

> **Course project:** this solution is part of the main project submitted to pass the course **02160 Agile Object-oriented Software Development** (10 ECTS) at the **Technical University of Denmark (DTU)** in Spring 2021 (F21).

![UML class diagram](UMLdiagram.png)

---

## Quick start (no build needed)

1. Install **Java 8 or newer** (`java -version` should work in a terminal).
2. Download `RemoteContainerManagement-1.0.0.zip` from the [Releases](../../releases) page and unzip it.
3. Start the app:
   - **Windows:** double-click `run.bat`
   - **macOS / Linux:** run `./run.sh`
4. Log in with one of the demo accounts below.

> Keep all the unzipped files together in one folder. The app reads and writes `client_database.json`, `container_database.json` and `journey_database.json` in the folder it is started from. That is why the launch scripts change to the app's folder first.

### Demo accounts

| Role | Username | Password |
|---|---|---|
| Logistics company | `company` | `company` |
| Client | `Alan.Mansour@mail.com` | `0000` |
| Client | `Javier.Almendra@mail.com` | `0000` |
| Client | `Kristyn.Korboe@mail.com` | `0000` |
| Client | `Ousama.Mhadden@mail.com` | `0000` |
| Client | `Parsa.Mehrizi@mail.com` | `0000` |

Clients log in with their **email address**. The sample data includes 6 clients, 40 containers and 5 journeys (for example Copenhagen → Oslo).

---

## What you can do

### As the logistics company

![Company main menu](company_side.png)

*The company's main menu after logging in as `company`.*

| Area | Actions |
|---|---|
| **Clients** | List all clients, filter by client ID or email, and add new clients. The app rejects a new client whose email or phone number is already in use. |
| **Containers** | Register new containers at a location, search by ID, owner, position, content type, company or journey, show only available containers, remove containers, and save changes. |
| **Journeys** | Create a journey (origin, destination, departure and arrival dates). The app gives it a unique ID such as `CO23143`, built from the first letters of origin and destination. You can also search journeys, update the position of every container on a journey, set the departure date, mark a journey as arrived today, and complete a journey. Completing a journey removes it and makes its containers available again. |
| **Journey containers** | See which containers are on a journey and remove a container from it. |
| **Container status** | Record a reading (date, temperature, humidity, pressure) for a container. Each reading is added to that container's history. |
| **History** | Show the full sensor and position history of any container. |

### As a client

![Client main menu](client_side.png)

*A client's main menu after logging in as `Alan.Mansour@mail.com`.*

| Area | Actions |
|---|---|
| **Book containers** | Enter origin, destination, company, content type and how many containers you need. The app finds matching journeys and the containers available at the origin. If there are fewer containers than you asked for, it offers you the smaller number. Then you pick a journey to register the containers to. |
| **My journeys** | See the journeys that carry your containers, list your containers on each one, and open any container's history. |
| **Friends** | Share your information with another client by entering their email. You can see the journeys of clients who have shared with you. |
| **Personal info** | Update your name, birth date, email, phone number and password. The app keeps email addresses and phone numbers unique. |

Dates are entered as `dd/MM/yyyy`.

---

## Building from source

Requirements: **JDK 8 or newer** and **Maven 3.6+**.

```bash
git clone https://github.com/alanmansour/Remote-Container-Management.git
cd Remote-Container-Management

mvn clean package      # compiles, runs all tests, builds the jars
java -jar target/remote-container-management-1.0.0-jar-with-dependencies.jar
```

Run the `java -jar` command from the project root, so the app finds the JSON databases and `cargo_blue.gif`.

`mvn package` produces two jars in `target/`:

| File | Contents |
|---|---|
| `remote-container-management-1.0.0-jar-with-dependencies.jar` | Runnable jar with all libraries included. This is the one to use. |
| `remote-container-management-1.0.0.jar` | The project's classes only. |

### Using an IDE

This is a standard Maven project. Open the folder in IntelliJ IDEA or VS Code, or use *File → Import → Existing Maven Projects* in Eclipse. Then run `controller.ApplicationController`.

---

## Testing

```bash
mvn test
```

The suite has **299 tests**, and all of them pass:

| Suite | Tests |
|---|---|
| JUnit unit tests (`ClientTest`, `ClientDatabaseTest`, `ContainerTest`, `ContainerDatabaseTest`, `JourneyTest`, `JourneyDatabaseTest`, `HistoryBookTest`, `LogisticsCompanyTest`) | 208 |
| Cucumber BDD scenarios (17 `.feature` files in `src/main/resources`) | 91 |

The Cucumber features describe the system's behaviour in plain English. Examples are `BookContainer.feature`, `CreateJourney.feature` and `SharingInformation.feature`, and they are a good place to start reading.

Several tests create, overwrite or delete the JSON database files. Maven therefore runs the tests in `target/test-workdir/`, which starts as a copy of the databases, so building or testing never changes the real data in the project root.

---

## How it works

### Architecture

The code follows **Model-View-Controller**:

```
src/main/java/
├── management/      Model: the domain classes and their data stores
│   ├── LogisticsCompany     Singleton that owns the three databases and creates clients
│   ├── Client               A client's details, password and friends list
│   ├── Container            A container's position, owner, contents, current readings and HistoryBook
│   ├── Journey              ID, origin, destination, departure and arrival dates
│   ├── HistoryBook          Time series of date, temperature, humidity, pressure and position
│   ├── ClientDatabase       ┐
│   ├── ContainerDatabase    ├ Lists of records, saved to and loaded from JSON;
│   └── JourneyDatabase      ┘ each also serves as a Swing table model
├── controller/      Controllers: one per window, plus login and session handling
│   └── ApplicationController   Entry point (main method)
├── view/            Swing windows (JFrame) and error dialogs
├── serialization/   Custom Jackson key (de)serialisers for the Journey → containers map
├── response/        ResponseObject: the code and message that operations return
└── utils/           Swing GridBagLayout helper
```

How a session runs:

1. `ApplicationController.main` loads the three databases through `LogisticsCompany.getInstance()` and opens `LoginView`.
2. `LoginController` checks the credentials. The username `company` gets the company role. Any other username is treated as a client email and checked against `ClientDatabase`.
3. Each menu button creates a controller and its view. The controller changes the model, and the view shows the model in a `JTable`.

The database classes extend `AbstractTableModel`, so a Swing table can display them directly.

### Data storage

All data is kept in three pretty-printed JSON files, which Jackson reads and writes:

| File | Contents |
|---|---|
| `client_database.json` | Clients with their details and the IDs of friends who shared with them |
| `container_database.json` | Every container with its current state and full history |
| `journey_database.json` | Each journey (as a text key) mapped to the containers on it |

A database class loads its file with `pull()`, saves the current data with `push()`, and replaces the file with an empty database with `produce()`. To reset the demo data, restore the three JSON files from the repository.

### Response codes

Model operations return a `ResponseObject` with a code and a message. Codes below 100 mean success, and codes from 100 up mean failure. Examples are `110 Container is not found`, `120 Journey is not found` and `210 Necessary parameters are not entered`.

> **Note for developers:** some success codes are written with a leading zero, such as `010` or `020`. Java reads a number with a leading zero as **octal**, so `010` is 8 at runtime. Comparisons still work because the tests use the same literals, but keep this in mind before printing codes or comparing them with decimal values.

---

## Project structure

```
.
├── pom.xml                  Maven build (Java 8 target; produces the runnable jar)
├── src/main/java/           Application source (see Architecture above)
├── src/main/resources/      Cucumber .feature files
├── src/test/java/           JUnit tests and Cucumber step definitions
├── client_database.json     ┐
├── container_database.json  ├ Sample data used by the app
├── journey_database.json    ┘
├── cargo_blue.gif           Main-menu banner image
├── company_side.png         Screenshot: company main menu
├── client_side.png          Screenshot: client main menu
├── UMLdiagram.png / .ucls   Class diagram (ObjectAid format for .ucls)
└── .classpath, .project     Eclipse project files
```

---

## Known limitations

This is an educational project, so some parts are kept simple on purpose:

- **Passwords are stored in plain text** in `client_database.json`, and the company account is the fixed pair `company` / `company`. Do not use real credentials.
- The app expects to be **started from the folder that holds the data files**. If it starts elsewhere, it cannot find the databases or the banner image.
- Some screens keep changes in memory until you press **Save Changes** or **Permanently save changes**.
- One user at a time. Two copies of the app running on the same files will overwrite each other's changes.

---

## Built with

- Java 8 and Swing
- [Jackson](https://github.com/FasterXML/jackson) for JSON
- [Apache Commons Text / Lang](https://commons.apache.org/) for string helpers
- [JUnit 4](https://junit.org/junit4/) and [Cucumber](https://cucumber.io/) 5 for tests
- Maven for the build
