![Online Examination System](docs/cover.svg)

Create an exam, assign questions and review results in a browser. A Spring Boot API handles application data, while a separate Python service handles proctoring.

[Run locally](#run-locally) · [Database diagram](database/ER_DIAGRAM.md) · [Exam editor](frontend/create_exam.html) · [Student view](frontend/take_exam.html)

<details>
<summary>Preview the portal landing page</summary>

![Local portal entry page](docs/portal.jpg)

</details>

## Follow an exam

| Role | Workflow | Source |
| --- | --- | --- |
| Administrator | Prepare the question bank and create an exam | [Question bank](frontend/question_bank.html) |
| Student | Sign in, find an exam and submit answers | [Student dashboard](frontend/student_dashboard.html) |
| Reviewer | Inspect recorded results | [Results](frontend/view_results.html) |

```mermaid
flowchart LR
  UI[HTML and JavaScript · 7001] --> API[Spring Boot · 8081]
  API --> DB[(MySQL)]
  UI -->|Camera frames| P[Flask · 7003]
  P --> API
```

## Run locally

Use Java 17, Maven, Python and a disposable local MySQL instance.

> [!WARNING]
> The bundled schema starts by dropping the existing `online_exam_system` database. Use a fresh database instance. Never run it against data you need to keep.

1. Create an empty `online_exam_system` database on the isolated instance. The template enables Hibernate schema updates.
2. Copy [application.properties.template](backend/src/main/resources/application.properties.template) to `application.properties` in the same directory. Set the local MySQL credentials and a random JWT secret of at least 64 characters. Keep that file private.
3. Activate a Python virtual environment and run `python -m pip install -r proctoring-service/requirements.txt`.
4. On Windows run [start_all.bat](start_all.bat) from the project root. Alternatively, start each service in its own terminal.

| Working directory | Command |
| --- | --- |
| `backend` | `mvn spring-boot:run` |
| `frontend` | `python -m http.server 7001 --bind 127.0.0.1` |
| `proctoring-service` | `python app.py` |

## Check the setup

Wait for Spring Boot to finish starting, then open [the portal](http://127.0.0.1:7001), choose Login and select Sign up. Use a fictional test account. Confirm that you can sign in again before testing the exam flow.

The [browser client](frontend/js) uses `127.0.0.1:8081/api`. If the page opens but sign-in fails, check the database connection and [IPv4 configuration](WHY_127.0.0.1.md). Test camera features only with consent. Automated flags need human review.

## Build checks

[GitHub Actions](https://github.com/satyamkumar68/online-exam-system/actions/workflows/build.yml) runs `mvn -B -ntp -f backend/pom.xml verify` with Java 17 and compiles the Python service to check syntax. These checks do not start MySQL, use a camera or run a student session.
