# Branch: `Web-App-Spring-Boot`
> **Topic:** Spring MVC Web App — Controllers, JSP Views, REST Basics, ModelAndView

---

## 📌 What This Branch Is About

Introduces **Spring MVC** as a web framework. Covers how to handle HTTP requests with controllers, return views (JSP), pass data to views, and also introduces the basics of `@RestController` with `@RequestBody` / `@ResponseBody` for JSON responses.

---

## 🏷️ Spring Annotations / Tags Used

| Annotation | Used On | One-line Description |
|---|---|---|
| `@SpringBootApplication` | Main class | Bootstraps the Spring Boot app with auto-config and component scan |
| `@Controller` | `HomeController` | Marks class as a Spring MVC controller that returns view names |
| `@RestController` | `AlienController` | Combines `@Controller` + `@ResponseBody`; returns data (JSON) not views |
| `@RequestMapping("home")` | `HomeController.home()` | Maps HTTP requests to `/home` URL to this method |
| `@PostMapping("add-alien")` | `AlienController` | Maps HTTP POST to `/add-alien` |
| `@GetMapping("add-alien")` | `AlienController` | Maps HTTP GET to `/add-alien` |
| `@RequestParam("name")` | Method param | Binds a URL query parameter (e.g. `?name=foo`) to a method argument |
| `@RequestBody` | Method param | Deserializes the HTTP request body (JSON) into a Java object |
| `@ResponseBody` | Method / class | Serializes the return value as HTTP response body (JSON/XML) instead of a view |

---

## 🧠 Spring / MVC Concepts Learnt

| Concept | One-line Description |
|---|---|
| **Spring MVC** | A web framework layered on top of Spring; maps requests to Java methods |
| **`@Controller` vs `@RestController`** | `@Controller` returns view names; `@RestController` returns serialized data |
| **`ModelAndView`** | Object used to pass both the view name and model data to a JSP |
| **`mv.addObject("obj", alien)`** | Adds the `alien` object to the model so the JSP can access it via EL (`${obj.aname}`) |
| **`mv.setViewName("home")`** | Tells Spring MVC which view (JSP) to render |
| **JSP as View Layer** | JavaServer Pages used to render dynamic HTML using EL (`${...}`) expressions |
| **Model Binding (POJO as param)** | Spring auto-maps URL query params to a POJO's fields (e.g. `Alien alien` in method param) |
| **`@RequestBody` JSON parsing** | Spring uses Jackson to auto-deserialize incoming JSON body into a Java object |
| **`application.properties` view config** | `spring.mvc.view.prefix` / `spring.mvc.view.suffix` configure JSP view resolution |
| **`HttpSession`** | Servlet-level session object for storing user data across requests |
| **`HttpServletRequest`** | Low-level servlet request object (shown in commented code as an alternative to `@RequestParam`) |

---

## 📁 Project Structure

```
mywebapp/
├── MywebappApplication.java     ← @SpringBootApplication main entry
├── Alien.java                   ← Simple POJO (aid, aname, alang) — model/DTO
├── HomeController.java          ← @Controller: handles /home with ModelAndView + JSP view
├── AlienController.java         ← @RestController: POST/GET /add-alien with @RequestBody
└── webapp/pages/home.jsp        ← JSP view using EL to display model attributes
```

---

## ⚙️ Dependencies (`pom.xml`)

| Dependency | Purpose |
|---|---|
| `spring-boot-starter-webmvc` | Spring MVC + embedded Tomcat |
| `tomcat-jasper` | Needed to compile and render JSP files |

---

## ⚙️ `application.properties` Config

```properties
spring.mvc.view.prefix=/pages/     # JSP files are in webapp/pages/
spring.mvc.view.suffix=.jsp        # Append .jsp to view names returned by controllers
```

---

## 🔑 Key Takeaways

- `@Controller` + `ModelAndView` is the pattern for server-side rendered JSP views
- `@RestController` skips view resolution — it writes directly to the HTTP response body
- Spring MVC can auto-bind URL query params to POJO fields (no `@RequestParam` needed per field)
- `@RequestBody` enables JSON → Java object conversion via Jackson
- JSP views need `tomcat-jasper` explicitly; Spring Boot doesn't include it by default
- `spring.mvc.view.prefix/suffix` saves repeating full paths in every controller return value
