# TP 8 — Spring @RestController

API REST bancaire `ms-banque-restcontroller` : entité `Compte` persistée dans **H2**, exposée via
un contrôleur **Spring MVC `@RestController`** (`ResponseEntity`, `@PathVariable`, `@RequestBody`),
en **JSON et XML**.

## Application Startup

![Application Startup](screenshots/01-execution.png)

## API REST — JSON et XML

![JSON / XML](screenshots/02-json-xml.png)

## Documentation Swagger

![Swagger](screenshots/03-swagger.png)

## Endpoints (`/comptes`)

| Méthode | Endpoint | Code |
|---|---|---|
| GET | `/comptes` | 200 |
| GET | `/comptes/{id}` | 200 / 404 |
| POST | `/comptes` | 201 |
| PUT | `/comptes/{id}` | 200 / 404 |
| DELETE | `/comptes/{id}` | 200 / 404 |
| GET | `/comptes/type/{type}` | 200 |
| GET | `/comptes/solde-total` | 200 |

## Exécution

```bash
mvn clean package
java -jar target/ms-banque-restcontroller.jar      # http://localhost:8080
```

- Swagger UI : `http://localhost:8080/swagger-ui.html`
- Console H2 : `http://localhost:8080/h2-console` (`jdbc:h2:mem:banque`)
