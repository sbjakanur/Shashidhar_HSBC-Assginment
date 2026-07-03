# Java Market API

Spring Boot service for market summaries, segment analysis, record browsing, health checks, and what-if estimates.

## Structure

```text
java-api/
  src/
    main/
      java/
      resources/
    test/
      java/
  .mvn/
  Dockerfile
  pom.xml
```

## Run Locally

```powershell
.\mvnw.cmd spring-boot:run
```

The service reads market data from `MARKET_DATASET_PATH`, defaulting to the shared dataset configuration used by Docker Compose.

