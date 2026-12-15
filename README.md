# Spring Boot Config Server

A centralized configuration server built with **Spring Boot** and **Spring Cloud Config**. This service externalizes application properties across multiple environments (`default`, `dev`, and `prod`) by fetching YAML configuration files directly from a remote Git repository and exposing them over HTTP endpoints.

---

## 🚀 Features

* Centralized externalized configuration management with `@EnableConfigServer`
* Remote Git repository integration (`sreepatil/app-configuration`)
* Environment-specific profile resolution (`default`, `dev`, `prod`)
* RESTful HTTP endpoints to inspect and serve YAML/JSON property sources
* Built on Java 21 and Spring Boot 4.2.0

---

## 🛠️ Technologies Used

| Technology | Purpose |
| :--- | :--- |
| **Java 21** | Programming Language |
| **Spring Boot 4.2.0** | Application Framework |
| **Spring Cloud Config Server** | Centralized Configuration Management |
| **Spring Cloud 2026.0.0** | Microservices Dependency Management |
| **Git / GitHub** | Backing Configuration Store |
| **Maven** | Build & Dependency Management |

---

## 🏗️ Project Architecture

```text
  Microservice Client / Browser
                |
                v  (HTTP GET /{application}/{profile})
   Spring Cloud Config Server (:9090)
                |
                v  (Clones & Reads YAML)
  GitHub Config Repository (app-configuration)
   ├── configdemo.yml       (default)
   ├── configdemo-dev.yml   (dev)
   └── configdemo-prod.yml  (prod)
