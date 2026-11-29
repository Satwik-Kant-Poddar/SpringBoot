# Branch: `Spring-jpa`
> **Topic:** Spring Data JPA — ORM, CrudRepository, Derived Query Methods, Custom JPQL Queries

---

## 📌 What This Branch Is About

Introduces **Spring Data JPA** with an H2 in-memory database. Covers mapping a Java class to a database table using JPA annotations, performing CRUD operations via `CrudRepository`, using Spring's auto-generated query methods by method name, and writing custom JPQL queries with `@Query`.

---

## 🏷️ Spring / JPA Annotations Used

| Annotation | Used On | One-line Description |
|---|---|---|
| `@SpringBootApplication` | Main class | Bootstraps the app with JPA auto-configuration |
| `@Entity` | `Alien` model | Marks the class as a JPA entity — maps to a database table named `alien` |
| `@Id` | `Alien.aid` field | Marks the field as the primary key of the table |
| `@Controller` | `AlienController` | Spring MVC controller returning JSP views |
| `@Autowired` | `AlienRepo repo` | Injects the JPA repository bean automatically |
| `@RequestMapping(...)` | Controller methods | Maps URLs to handler methods |
| `@RequestParam` | Method param | Binds query string params (e.g. `?aid=101`) to method arguments |
| `@Query(...)` | `AlienRepo` method | Defines a custom JPQL query instead of using the auto-derived method name |

---

## 🧠 Spring / JPA Concepts Learnt

| Concept | One-line Description |
|---|---|
| **JPA (Jakarta Persistence API)** | Standard API for mapping Java objects to relational database tables |
| **`@Entity`** | Tells JPA/Hibernate that this class is a database table |
| **`@Id`** | Marks the primary key field of the entity |
| **H2 In-Memory Database** | A lightweight, embedded database that lives in RAM — no installation needed |
| **`spring.datasource.url=jdbc:h2:mem:testdb`** | Configures H2 to run fully in-memory with the name `testdb` |
| **`spring.h2.console.enabled=true`** | Enables the H2 web console at `/h2-console` for browsing the database |
| **`data.sql`** | SQL file auto-run at startup to seed the database with initial rows |
| **`spring.jpa.defer-datasource-initialization=true`** | Ensures `data.sql` runs after JPA creates tables (required with Spring Boot 2.5+) |
| **`spring.jpa.show-sql=true`** | Prints every SQL statement Hibernate executes to the console |
| **`CrudRepository<T, ID>`** | Spring Data interface that provides built-in CRUD methods (save, findById, deleteById, etc.) |
| **`repo.save(alien)`** | INSERT or UPDATE the entity in the database |
| **`repo.findById(id)`** | SELECT by primary key — returns `Optional<Alien>` |
| **`repo.deleteById(id)`** | DELETE row by primary key |
| **`Optional<T>`** | Java wrapper to safely handle possibly-null values from `findById` |
| **Derived Query Methods** | Spring auto-generates SQL from method names, e.g. `findByTech` → `SELECT * WHERE tech=?` |
| **`findByAidGreaterThan(Integer aid)`** | Auto-generated query: `SELECT * FROM alien WHERE aid > ?` |
| **`@Query("from Alien where tech=?1 order by aname")`** | Custom JPQL query — uses entity class name, not table name |
| **JPQL (Jakarta Persistence Query Language)** | Object-oriented query language operating on entity classes, not raw SQL tables |
| **`ModelAndView`** | Passes model data + view name together to the JSP renderer |
| **JSP Views** | Server-side rendered pages displaying entity data |

---

## 📁 Project Structure

```
bootjpa/
├── BootjpaApplication.java                    ← Main entry point
├── Controller/
│   └── AlienController.java                   ← @Controller: CRUD endpoints with JSP views
├── dao/
│   └── AlienRepo.java                         ← extends CrudRepository; derived + @Query methods
├── model/
│   └── Alien.java                             ← @Entity, @Id — maps to H2 `alien` table
└── resources/
    ├── application.properties                 ← H2, JPA, SQL config
    └── data.sql                               ← Seed data inserted at startup
```

---

## ⚙️ Dependencies (`pom.xml`)

| Dependency | Purpose |
|---|---|
| `spring-boot-starter-data-jpa` | JPA + Hibernate ORM |
| `spring-boot-starter-webmvc` | Spring MVC for web controllers |
| `spring-boot-h2console` | H2 web console |
| `h2` (runtime) | H2 in-memory database driver |
| `tomcat-jasper` | JSP rendering support |

---

## 📋 Endpoints

| URL | Method | Description |
|---|---|---|
| `/` | GET | Returns home JSP |
| `/addAlien` | GET/POST | Saves a new alien (params from query string) |
| `/getAlien?aid=101` | GET | Finds alien by ID, shows in JSP |
| `/getAlienByTech?tech=Java` | GET | Lists aliens by tech (logs to console) |
| `/getAlienGreaterAid?aid=102` | GET | Lists aliens with ID > given value |
| `/getAlienTechSorted?tech=Java` | GET | Lists aliens by tech, sorted by name (custom `@Query`) |
| `/deleteAlien?aid=101` | GET | Deletes alien by ID, shows deleted record in JSP |

---

## 🔑 Key Takeaways

- `@Entity` + `@Id` is the minimum to make a class a JPA-managed table
- `CrudRepository` gives free CRUD with zero SQL written
- Method names like `findByTech`, `findByAidGreaterThan` auto-generate SQL — no implementation needed
- `@Query` with JPQL unlocks custom sorting/filtering not covered by naming conventions
- H2 + `data.sql` is perfect for learning — no external database setup required
- `Optional.orElse(new Alien())` is a clean way to handle "not found" cases
