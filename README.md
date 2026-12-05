<div align="center">

<img src="assets/JRoboStack-cover-modified.png" alt="JRoboStack cover" width="100%" />

# JRoboStack

**A Spring Boot Todo app tested at three levels: JUnit 5 + Mockito unit tests, a Robot Framework + Selenium UI suite and a Postman request collection.**

<p>
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java" />
  <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" alt="Spring Boot" />
  <img src="https://img.shields.io/badge/JUnit_5-25A162?style=for-the-badge&logo=junit5&logoColor=white" alt="JUnit 5" />
  <img src="https://img.shields.io/badge/Robot_Framework-000000?style=for-the-badge&logo=robotframework&logoColor=white" alt="Robot Framework" />
  <img src="https://img.shields.io/badge/Selenium-43B02A?style=for-the-badge&logo=selenium&logoColor=white" alt="Selenium" />
</p>

<a href="https://khaledashraf.vercel.app/en/projects/jrobostack"><b>Portfolio</b></a> &nbsp;•&nbsp; <a href="https://github.com/KhaledAshrafH/JRoboStack/issues"><b>Report an Issue</b></a>

</div>

---

## 📖 About

**JRoboStack** is the test project for a small **Todo application**, built for the *Software Testing & Quality Assurance* course at FCAI, Cairo University. The app has a Spring Boot REST backend and an HTML/jQuery front end. It is tested at three levels:

- **Unit tests** for the backend service and controller (JUnit 5 + Mockito).
- **Browser tests** for the UI (Robot Framework + SeleniumLibrary on Chrome).
- **API requests** in a Postman collection.

## ✨ What's Tested

### 🧪 Backend: JUnit 5 + Mockito

| Test class | Tests | What it covers |
|---|:-:|---|
| `TodoServiceImplTest` | 12 | Real service: create (valid, `null`, empty title, empty description), read (existing, unknown, `null`, empty id), update, delete, list, list completed |
| `TodoControllerTest` | 10 | Controller with a `@Mock` service (`@InjectMocks`): `200 OK` on success and `400 Bad Request` when the service throws `IllegalArgumentException`, for all 6 endpoints |
| `SoftwareTestingApplicationTests` | 1 | Spring context loads |

- **Result:** 23 tests, 0 failures (run with `./mvnw test` on JDK 17).
- **Coverage** measured with JaCoCo 0.8.12 over the same run: **86.3 % of instructions, 89.0 % of lines, 91.7 % of branches**. `TodoServiceImpl` alone: 95.2 % of lines.
- The service test cases are labelled with the control-flow-graph paths they cover (for example `// 1 3 5 6`), from the course's **graph coverage** exercise.
- The IntelliJ HTML reports of the original run are in [`Software-Testing-Backend/Reprots/`](Software-Testing-Backend/Reprots).

### 🤖 Front end: Robot Framework + Selenium

`Software-Testing-Frontend/Todo.robot` opens Chrome on `http://127.0.0.1:5500/todo.html` for each scenario:

| Scenario | Checks |
|---|---|
| 1. Add new TODO | Types `Task1` / `Description1`, submits, and looks for the row in the table |
| 2. Delete | Deletes the first row and checks it is gone |
| 3. Update completion | Ticks and unticks the first row's checkbox |
| 4. Get all TODOs | Clicks **List All**; every row has an id, title and description, and ids are unique |
| 5. Get completed TODOs | Clicks **List Completed**; every listed checkbox is ticked |

**Result:** 5/5 passed against a fresh backend that already held two todos (headless Chrome 158, ChromeDriver 158, Robot Framework 7.5.1, SeleniumLibrary 6.9.0). For that run Chrome was started headless with `--no-sandbox`, and jQuery 3.6.0 / Bootstrap 4.1.3 were served locally because the test machine had no CDN access; the test steps were not changed.

### 📮 API: Postman

[`Software-Testing-Assi3-PostmanCollection`](Software-Testing-Assi3-PostmanCollection) is a Postman v2.1 collection with **6 requests**, one per endpoint. The requests have no test scripts, so results are checked by reading the responses.

## 🔌 API Under Test

The backend keeps todos in an in-memory list, so data is lost on restart. Endpoints are at the root path (`@RestController("/todo")` sets the bean name, not a URL prefix) and CORS allows every origin.

| Method | Endpoint | Success | Error |
|---|---|---|---|
| `POST` | `/create` (JSON `title`, `description`) | `200` + the new todo | `400` for an empty title or description |
| `GET` | `/read?id=` | `200` + the todo | `400` for an unknown id |
| `PUT` | `/update?id=&completed=` | `200` + the updated todo | `400` for an unknown id or a missing `completed` |
| `DELETE` | `/delete?id=` | `200` | `400` for an unknown id |
| `GET` | `/list` | `200` + all todos | |
| `GET` | `/listCompleted` | `200` + completed todos | |

```text
$ curl -X POST localhost:8080/create -H 'Content-Type: application/json' \
       -d '{"title":"Hello","description":"Software testing"}'
{"id":"1","title":"Hello","description":"Software testing","completed":false}

$ curl -X PUT 'localhost:8080/update?id=1&completed=true'
{"id":"1","title":"Hello","description":"Software testing","completed":true}
```

> [!WARNING]
> **Bugs found by running the app and the suites:**
> - **Duplicate ids.** A new id is `list size + 1`. Create todos 1 and 2, delete 1, create another: it also gets id `2`. `read`, `update` and `delete` then act on the *last* match.
> - A `create` request without a `title` (or `description`) field returns **500**, not 400: `getTitle().isEmpty()` throws `NullPointerException`, which the controller does not catch.
> - **The UI suite depends on existing data.** On an empty backend, scenario 2 deletes the only todo, so scenarios 3 and 4 fail and scenario 5 passes without checking anything.
> - **Some UI checks cannot fail:**
>   - Scenario 1 uses `Element Text Should Be` on the inputs. An input's *text* is always empty (its content is its *value*), so the check passes even when the fields are not cleared. `Textfield Value Should Be` is the right keyword.
>   - Scenario 4's `Remove Duplicates` returns a new list and the result is not saved, so the unique-id check passed even while the table showed two todos with id `3`.
> - Scenario 2 compares texts in `IF` without quotes. When another row has the same id (see the first bug), Robot evaluates `Task1 == Task1` as Python and fails with `NameError`.
> - Scenario 4 reads the rows before the **List All** response redraws the table, so it can fail with `StaleElementReferenceException`.

## 🛠️ Tech Stack

| Area | Technologies |
|---|---|
| **Application under test** | Spring Boot 3.0.6 REST API (Java 17, Lombok, in-memory list), HTML + jQuery 3.6 + Bootstrap 4.1 front end |
| **Unit testing** | JUnit 5, Mockito (MockitoExtension), Spring Boot Test |
| **UI automation** | Robot Framework, SeleniumLibrary, Chrome + ChromeDriver |
| **API requests** | Postman collection (v2.1) |
| **Build** | Maven (wrapper included) |

## 📁 Project Structure

```text
JRoboStack
├── Software-Testing-Backend/                 # Spring Boot app + JUnit tests (Maven)
│   ├── src/main/java/com/fcai/SoftwareTesting/
│   │   ├── SoftwareTestingApplication.java
│   │   └── todo/                             # Todo, TodoCreateRequest, TodoController, TodoService, TodoServiceImpl
│   ├── src/test/java/com/fcai/SoftwareTesting/
│   │   ├── TodoServiceImplTest.java          # 12 tests
│   │   ├── TodoControllerTest.java           # 10 tests (Mockito)
│   │   └── SoftwareTestingApplicationTests.java
│   └── Reprots/                              # IntelliJ HTML test reports
├── Software-Testing-Frontend/
│   ├── todo.html, js/todo.js                 # UI (jQuery + AJAX to localhost:8080)
│   └── Todo.robot                            # Robot Framework suite (5 scenarios)
├── Software-Testing-Assi3-PostmanCollection  # Postman v2.1 collection (JSON, 6 requests)
└── Info.txt                                  # team names and IDs
```

## 🚀 Getting Started

**Prerequisites:** JDK 17, Python 3, Google Chrome. The pinned Lombok (1.18.26, from Spring Boot 3.0.6) does not compile on JDK 21.

### 1. Backend and unit tests

```bash
git clone https://github.com/KhaledAshrafH/JRoboStack.git
cd JRoboStack/Software-Testing-Backend
sh mvnw test             # 23 tests
sh mvnw spring-boot:run  # API on http://localhost:8080
```

> [!NOTE]
> `mvnw` is committed without the executable bit, so `./mvnw` gives "Permission denied". Use `sh mvnw` or run `chmod +x mvnw` once. On JDK 21, `mvn -Dlombok.version=1.18.30 test` also works.

### 2. UI tests

The suite expects the page on `http://127.0.0.1:5500` (the VS Code *Live Server* default) and the backend on port 8080 with **at least one todo** already added.

```bash
cd JRoboStack/Software-Testing-Frontend
python3 -m http.server 5500 --bind 127.0.0.1   # in its own terminal
pip install robotframework robotframework-seleniumlibrary
robot Todo.robot
```

The page loads jQuery and Bootstrap from CDNs, so it needs internet access. Selenium 4 finds a matching ChromeDriver on its own.

### 3. API requests

Import `Software-Testing-Assi3-PostmanCollection` into Postman and send the requests to the running backend. Send **create** before **read**: the collection starts with `read?id=1`, which returns `400` on an empty server.

## 🗺️ Roadmap

- [ ] Generate ids with a counter (or UUID) instead of `size + 1`
- [ ] Return 400 for a missing `title`/`description` (validate with `@NotBlank` + `@Valid`)
- [ ] Make each UI scenario create its own data, and wait for the table to redraw
- [ ] Use `Textfield Value Should Be` and assign the result of `Remove Duplicates`
- [ ] Add Postman test scripts (status code and body checks) so the collection runs in Newman
- [ ] Add the JaCoCo plugin to `pom.xml` and run the tests in GitHub Actions
- [ ] Rename the `Reprots/` folder to `Reports/`

## 👥 Team

| Name | GitHub |
|---|---|
| Khaled Ashraf Hanafy | [@KhaledAshrafH](https://github.com/KhaledAshrafH) |
| Kareem Galal Zaki | [@kareemgalall](https://github.com/kareemgalall) |
| Samah Moustafa Hussien | [@Samah-20190248](https://github.com/Samah-20190248) |
| Ayatullah Esam El-din | [@oshaesam1](https://github.com/oshaesam1) |

## 🙏 Acknowledgments

Built for the *Software Testing & Quality Assurance* course at the Faculty of Computers and Artificial Intelligence, Cairo University. Thanks to Dr. Desouky Abd ElQawy for the guidance throughout the course.

## 📄 License

Distributed under the **MIT License**. See [`LICENSE.md`](LICENSE.md) for details.

---

<div align="center">
  <sub>Built by <a href="https://github.com/KhaledAshrafH">Khaled Ashraf</a> &nbsp;·&nbsp; <a href="https://khaledashraf.vercel.app/en">Portfolio</a> &nbsp;·&nbsp; <a href="https://linkedin.com/in/5aleda4rf">LinkedIn</a></sub>
  <br />
  <sub>If you find this project useful, consider giving it a ⭐</sub>
</div>
