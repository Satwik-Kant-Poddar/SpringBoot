# Branch: `jpa-Rest`
> **Topic:** Spring Data JPA + REST API — Full CRUD REST endpoints, `@RestController`, HTTP verbs, `JpaRepository`, Content Negotiation

---

## 📌 What This Branch Is About

This is the **most complete branch** in the course — it combines Spring Data JPA with a proper REST API. Upgrades from `CrudRepository` to `JpaRepository`, replaces the JSP-based controller with a `@RestController` exposing JSON responses, and implements all HTTP CRUD verbs (GET, POST, PUT, DELETE) with path variables and request bodies.

---

## 🏷️ Spring Annotations / Tags Used

| Annotation | Used On | One-line Description |
|---|---|---|
| `@SpringBootApplication` | Main class | Bootstraps Spring Boot app |
| `@Entity` | `Alien` model | Maps the class to a JPA database table |
| `@Id` | `Alien.aid` | Marks the primary key field |
| `@RestController` | `AlienController` | Controller that writes directly to HTTP response as JSON/XML |
| `@RequestMapping("/")` | Method | Maps any HTTP method to a URL |
| `@PostMapping(path="/alien")` | Method | Maps HTTP POST to `/alien` — used to create a resource |
| `@GetMapping` (implicit via `@RequestMapping`) | Methods | Maps HTTP GET to retrieve resources |
| `@DeleteMapping(path="/alien/{aid}")` | Method | Maps HTTP DELETE to `/alien/{aid}` — removes a resource |
| `@PutMapping(path="/alien")` | Method | Maps HTTP PUT to `/alien` — full update of an existing resource |
| `@PathVariable("aid")` | Method param | Binds a URI path segment `{aid}` to a method parameter |
| `@RequestParam` | Method param | Binds a URL query string parameter to a method argument |
| `@RequestBody` | Method param | Deserializes the JSON HTTP request body into a Java object |
| `@ResponseBody` | Method | Serializes the return value as the HTTP response body |
| `@Autowired` | `AlienRepo repo` | Injects the JPA repository bean |
| `@Query(...)` | `AlienRepo` method | Custom JPQL query on the repository interface |

---

## 🧠 Spring / JPA / REST Concepts Learnt

| Concept | One-line Description |
|---|---|
| **REST (Representational State Transfer)** | Architectural style using HTTP verbs (GET/POST/PUT/DELETE) to operate on resources |
| **`@RestController`** | Shortcut for `@Controller` + `@ResponseBody` on every method — returns data, not views |
| **HTTP GET** | Used to **read/fetch** a resource — `@GetMapping` / `@RequestMapping` on read methods |
| **HTTP POST** | Used to **create** a new resource — `@PostMapping` with `@RequestBody` |
| **HTTP PUT** | Used to **update** an existing resource fully — `@PutMapping` with `@RequestBody` |
| **HTTP DELETE** | Used to **delete** a resource — `@DeleteMapping` with `@PathVariable` |
| **`@PathVariable`** | Extracts a value from the URL path, e.g. `/alien/101` → `aid = 101` |
| **`@RequestBody`** | Jackson auto-deserializes incoming JSON body `{"aid":1,"aname":"..."}` into `Alien` object |
| **JSON Serialization** | Spring auto-converts Java objects to JSON responses via Jackson |
| **Content Negotiation** | `produces={application/xml}` / `consumes={application/xml}` control request/response format |
| **`jackson-dataformat-xml`** | Adds XML serialization support; enables returning XML responses alongside JSON |
| **`JpaRepository<T, ID>`** | Extends `CrudRepository` with extra methods like `findAll()` returning `List<T>` |
| **`CrudRepository` vs `JpaRepository`** | `JpaRepository` adds batch ops, sorting, paging, and `findAll()` returning `List` not `Iterable` |
| **`repo.findAll()`** | Returns all records as a `List<Alien>` — added by `JpaRepository` |
| **`Optional<T>`** | Wraps nullable results from `findById`; use `.orElse(null)` or `.orElseGet(...)` |
| **Derived Query Methods** | Auto-generated SQL from method names: `findByTech`, `findByAidGreaterThan` |
| **Custom `@Query` JPQL** | `from Alien where tech=?1 order by aname` — JPQL operates on entity names not table names |
| **H2 In-Memory DB** | Lightweight embedded DB used for development; configured in `application.properties` |
| **`spring.jpa.show-sql=true`** | Logs every SQL statement Hibernate executes — useful for debugging |
| **`data.sql` seeding** | Auto-runs SQL inserts at startup to populate the H2 database |

---

## 📁 Project Structure

```
bootjpa/
├── BootjpaApplication.java                    ← Main entry point
├── Controller/
│   └── AlienController.java                   ← @RestController: full CRUD REST API
├── dao/
│   └── AlienRepo.java                         ← extends JpaRepository; derived + @Query methods
├── model/
│   └── Alien.java                             ← @Entity, @Id — JPA mapped entity
└── resources/
    ├── application.properties                 ← H2, JPA config
    └── data.sql                               ← Seed data for H2
```

---

## ⚙️ Dependencies (`pom.xml`)

| Dependency | Purpose |
|---|---|
| `spring-boot-starter-data-jpa` | JPA + Hibernate ORM |
| `spring-boot-starter-webmvc` | Spring MVC + embedded Tomcat |
| `spring-boot-h2console` | H2 browser-based console |
| `h2` (runtime) | H2 in-memory database |
| `tomcat-jasper` | JSP support (some legacy JSP endpoints still present) |
| `jackson-dataformat-xml` | XML serialization support for content negotiation |

---

## 📋 REST API Endpoints

| Method | URL | Description |
|---|---|---|
| `GET` | `/alien` | Get all aliens as JSON list |
| `GET` | `/alien/{aid}` | Get a single alien by ID (`@PathVariable`) |
| `POST` | `/alien` | Create a new alien (JSON `@RequestBody`) |
| `PUT` | `/alien` | Update an existing alien (JSON `@RequestBody`) |
| `DELETE` | `/alien/{aid}` | Delete alien by ID, returns deleted object |
| `GET` | `/getAlienByTech?tech=Java` | Filter aliens by tech (derived query) |
| `GET` | `/getAlienGreaterAid?aid=102` | Filter aliens with ID > value (derived query) |
| `GET` | `/getAlienTechSorted?tech=Java` | Sorted filter by tech (custom `@Query`) |

---

## 🔑 Key Takeaways

- `@RestController` is the standard for building REST APIs — no views, pure data
- Use `@PostMapping` / `@PutMapping` / `@DeleteMapping` for semantic HTTP verbs instead of generic `@RequestMapping`
- `@PathVariable` reads from the URL path; `@RequestParam` reads from query string; `@RequestBody` reads from body
- `JpaRepository` is preferred over `CrudRepository` — `findAll()` returns a `List` directly
- Jackson handles JSON ↔ Java conversion automatically; add `jackson-dataformat-xml` for XML support
- Content negotiation via `produces`/`consumes` attributes controls format without changing business logic
- `Optional.orElse(null)` is a clean pattern for "return object or null if not found" in REST responses
