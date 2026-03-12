# Projet Microservices COVID (Spring Cloud)

Plateforme microservices pour la gestion des cas COVID et la generation de rapports, avec configuration centralisee, discovery Eureka et routage via API Gateway.

## Description courte du repo (GitHub/GitLab)

Monorepo Spring Boot/Spring Cloud (Java 17) regroupant 5 microservices: Config Server, Eureka, API Gateway, enregistrement des cas COVID et reporting, avec communication via service discovery.

## Vue d'ensemble

Ce depot contient plusieurs applications Spring Boot independantes:

- `spring-cloud-config-server`: serveur de configuration centralisee (port `8888`)
- `eureka-registry-naming-server`: service discovery Eureka (port `8761`)
- `spring-cloud-gateway`: point d'entree API Gateway (port `8765` par defaut)
- `covid-case-registration`: gestion des cas COVID (port `8000` par defaut)
- `covid-reports`: agregation/statistiques des rapports (port `8100` par defaut)

## Stack technique

- Java 17
- Spring Boot 3.4.x
- Spring Cloud 2024.0.0
- Maven Wrapper (`mvnw`, `mvnw.cmd`)
- MySQL (utilise par `covid-case-registration` et `covid-reports`)

## Architecture (resume)

1. `spring-cloud-config-server` demarre et expose la configuration des services.
2. `eureka-registry-naming-server` demarre et permet l'enregistrement/decouverte des services.
3. Les microservices metier (`covid-case-registration`, `covid-reports`) s'enregistrent dans Eureka.
4. `spring-cloud-gateway` route les requetes vers les services metier via `lb://...`.

Routes Gateway configurees:

- `/{student-id}/agrosoft/covid/cases/**` -> `covid-case-registration`
- `/{student-id}/agrosoft/covid/reports/**` -> `covid-reports`

## Prerequis

- JDK 17 installe (`java -version`)
- Maven (optionnel, le wrapper est fourni)
- Une source de configuration compatible avec le Config Server
- Une base MySQL accessible pour les services qui en ont besoin

## Variables/proprietes de configuration

Les services metier utilisent des proprietes externalisees (ex: URL DB, credentials, URL Eureka, etc.).

Exemples observes dans les `application.properties`:

- `covid-case-registration.datasourceurl`
- `covid-case-registration.username`
- `covid-case-registration.password`
- `covid-case-registration.urlregistry`
- `covid-reports.datasourceurl`
- `covid-reports.username`
- `covid-reports.password`
- `covid-reports.urlregistry`
- `spring-cloud-gateway.urlregistry`

> Note: adaptez ces valeurs a votre environnement local ou distant.

## Demarrage local (Windows cmd)

Ouvrir 5 terminaux et lancer dans cet ordre:

```bat
cd /d C:\Workspace-IS\Projet\spring-cloud-config-server
mvnw.cmd spring-boot:run
```

```bat
cd /d C:\Workspace-IS\Projet\eureka-registry-naming-server
mvnw.cmd spring-boot:run
```

```bat
cd /d C:\Workspace-IS\Projet\covid-reports
mvnw.cmd spring-boot:run
```

```bat
cd /d C:\Workspace-IS\Projet\covid-case-registration
mvnw.cmd spring-boot:run
```

```bat
cd /d C:\Workspace-IS\Projet\spring-cloud-gateway
mvnw.cmd spring-boot:run
```

## Endpoints utiles

Via Gateway (recommande):

- `POST http://localhost:8765/wanmam-etu/agrosoft/covid/cases`
- `PUT http://localhost:8765/wanmam-etu/agrosoft/covid/cases`
- `GET http://localhost:8765/wanmam-etu/agrosoft/covid/cases/{nationalID}`
- `POST http://localhost:8765/wanmam-etu/agrosoft/covid/reports`
- `GET http://localhost:8765/wanmam-etu/agrosoft/covid/reports`
- `GET http://localhost:8765/wanmam-etu/agrosoft/covid/reports?state=...`

Acces directs (debug):

- `http://localhost:8000/wanmam-etu/agrosoft/covid/cases/...`
- `http://localhost:8100/wanmam-etu/agrosoft/covid/reports...`

## Tests

Executer les tests d'un service (exemple):

```bat
cd /d C:\Workspace-IS\Projet\covid-case-registration
mvnw.cmd test
```

## Structure du depot

```text
Projet/
  covid-case-registration/
  covid-reports/
  eureka-registry-naming-server/
  spring-cloud-config-server/
  spring-cloud-gateway/
  .gitignore
  README.md
```

## Publication Git (rappel)

Depuis la racine `Projet`:

```bat
git init
git add .
git commit -m "Initial commit: microservices Spring Cloud"
git branch -M main
git remote add origin <URL_DU_REPO>
git push -u origin main
```

