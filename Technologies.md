We are going to use:

### **Backend:**

* Java 21
* Spring Boot 4.1.0
* Maven 3.9.15
* MongoDB (Docker container mongo 7) — standalone, **not** a replica set, so multi-document transactions are unavailable
* Tomcat (embedded via Spring Boot)
* Git

Arriving with the Spring Boot 4.1.0 BOM: Jackson 3, JUnit 6, Testcontainers 2, MongoDB driver 5.8.

### **Quality gates:**

`mvn verify` is the gate — it runs the unit/slice suite *and* the integration suite, and needs Docker running because the integration tests start their own MongoDB via Testcontainers. `mvn test` runs only the fast suite.

* **Spotless** + google-java-format — layout. Enforced; `mvn spotless:apply` fixes it.
* **Checkstyle** — conventions, plus the project's own rules. Ratcheted, never allowed to rise.
* **Error Prone + NullAway** — correctness. Report-only for now.
* **JaCoCo** — coverage, merged across both suites, with an enforced floor.

### **Frontend:**

Still pending, will decide after the logic and backend classes are built and working.
