**This is a team-internal place to write down notes, for example to collect links on how to use a certain technology.**

<hr

**Table of contents:**

[[_TOC_]]

# HTTP
## HTTP Request
In our project, the client (app) will make requests to the server.
There are different methods of requests, the four most important one for us are:

- `GET` request: To retrieve data from a server (e.g. get a "website" (HTML document), JSON document etc.)
- `POST` request: To send data to a server (e.g. submitting a form)
- `PUT` request: To update data on the server, e.g. to update a user's username
- `DELETE` request: To delete data on the server

They're related to the acronym CRUD (Create (=POST), Read (=GET), Update (=PUT), Delete = (DELETE)).

## HTTP Response
The server will then send a response to the client. Those responses have a status code, e.g. `200` (OK), `404` (NOT FOUND), `500` (INTERNAL SERVER ERROR).

# Spring (Boot)
Our server uses Spring Boot, which is an "easier way" to use normal Spring, and it's widely used in the industry, among others because of its rich ecosystem.

## Spring Data JPA
Using Spring Data JPA (one of the available packages within the Spring ecosystem), we can use the Java Persistence API (JPA), to model entities without SQL, just by creating Java classes with annotations.

An example:
```java
@Entity
public class Employee {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @NotEmpty
    private String firstName;
}
```

## Spring Web / HTTP REST API

Using Spring Web (another Spring package), we can easily handle HTTP requests.

The following declares a method (within RestController) that will be executed when the server receives a `GET` request to the path "/employees" (so e.g. "localhost:8080/employees). 
```java
@GetMapping("/employees")
    public List<Employee> getEmployees() {
        return employeeRepository.findAll();
}
```
It returns all the employees as a list (that list will automatically be converted to JSON and sent to the client).