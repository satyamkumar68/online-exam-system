# Online Examination System

A browser-based exam platform with a Java backend and a separate Python service for proctoring.

## Run locally on Windows

1. Run `start_all.bat` from the project root.
2. Wait for `Started OnlineExamSystemApplication` in the backend log.
3. Open [the exam portal](http://127.0.0.1:7001), create an account and sign in.

## How the services connect

```mermaid
flowchart LR
  UI["Exam portal · HTML and JavaScript · 7001"] --> API["Spring Boot 3 · 8081"]
  Proctor["Proctoring · Flask · 7003"] --> API
```

Both clients use `127.0.0.1:8081` to reach the backend. If the portal opens but sign-in fails, check that Spring Boot has finished starting and that the client uses the IPv4 address above.

The previous implementation is in `_archive_20260214`.
