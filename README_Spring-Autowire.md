# Branch: `Spring-Autowire`
> **Topic:** Spring Boot Basics — IoC Container, Beans, Dependency Injection & Autowiring

---

## 📌 What This Branch Is About

This is the **entry-point branch** of the course. It demonstrates how Spring Boot manages objects (beans) using its IoC container, and how dependency injection works without manually wiring objects together.

---

## 🏷️ Spring Annotations / Tags Used

| Annotation | Used On | One-line Description |
|---|---|---|
| `@SpringBootApplication` | `FirstProjApplication` | Marks the main class; triggers component scan, auto-config, and Spring Boot setup |
| `@Component` | `Alien`, `Laptop` | Tells Spring to create and manage an instance of this class as a Spring Bean |
| `@Component("lap1")` | `Laptop` | Same as `@Component` but gives the bean a custom name `lap1` for lookup |
| `@Scope("prototype")` | `Alien` | Creates a **new** bean instance every time it is requested (default is singleton) |
| `@Autowired` | `Alien.laptop` field | Automatically injects the matching Spring bean — no manual `new` needed |
| `@Qualifier("lap1")` | `Alien.laptop` field | When multiple beans of same type exist, picks the one named `lap1` specifically |

---

## 🧠 Spring Concepts Learnt

| Concept | One-line Description |
|---|---|
| **IoC (Inversion of Control)** | Spring creates and manages objects; you don't use `new`, Spring does it for you |
| **Spring Bean** | Any object managed by the Spring container (created via `@Component` and siblings) |
| **Spring Container / Application Context** | The runtime context that holds all beans; retrieved via `SpringApplication.run()` |
| **`ConfigurableApplicationContext`** | Return type of `SpringApplication.run()` — used to fetch beans manually via `getBean()` |
| **`context.getBean(Alien.class)`** | Fetches the bean of type `Alien` from the Spring container |
| **Singleton Scope (default)** | Spring creates only one shared instance of a bean unless `@Scope("prototype")` is used |
| **Prototype Scope** | Each `getBean()` call gets a brand-new independent object |
| **Dependency Injection (DI)** | Spring automatically sets the `Laptop` field inside `Alien` without any manual wiring |
| **`@Autowired` by Type** | Spring finds a bean matching the field type and injects it automatically |
| **`@Qualifier`** | Disambiguates injection when multiple beans of the same type exist |

---

## 📁 Project Structure

```
FirstProj/
├── FirstProjApplication.java   ← @SpringBootApplication, main entry, getBean usage
├── Alien.java                  ← @Component, @Scope(prototype), @Autowired, @Qualifier
└── Laptop.java                 ← @Component("lap1"), simple bean with compile() method
```

---

## ⚙️ Dependencies (`pom.xml`)

| Dependency | Purpose |
|---|---|
| `spring-boot-starter` | Core Spring Boot (no web; just IoC container) |
| `spring-boot-starter-test` | Testing support |

---

## 🚀 Run Commands

```bash
./mvnw spring-boot:run          # Run the app directly
./mvnw clean package            # Build the JAR
java -jar target/FirstProj-0.0.1-SNAPSHOT.jar   # Run the built JAR
```

---

## 🔑 Key Takeaways

- Spring Boot auto-creates beans for classes annotated with `@Component`
- Use `@Scope("prototype")` to get a fresh object each time vs default singleton
- `@Autowired` removes manual dependency setup — Spring resolves by type
- `@Qualifier` is needed when Spring finds more than one bean of the same type
- The `ConfigurableApplicationContext` is the handle to the entire Spring container
