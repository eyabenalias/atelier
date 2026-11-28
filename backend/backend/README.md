# Architecture Web Distribuée : Eureka Server, Observabilité Actuator & API Gateway

Ce projet regroupe les travaux pratiques d'Architecture Web Distribuée (AWD) :
1. **Atelier 0 : Implémentation « Eureka Server » et microservices polyglottes (Spring Boot, Node.js, Python)**.
2. **Atelier 1 : Observabilité avec Spring Boot Actuator, Health Indicators, Metrics et intégration de la santé dans Eureka**.
3. **Atelier 6 : Implémentation « API Gateway » avec Spring Cloud Gateway, Load Balancing dynamique, Swagger unifié et Circuit Breaker Resilience4j**.

---

## 👥 Membres de l'Équipe
- **Étudiant 1** : [Nom & Prénom]
- **Étudiant 2** : [Nom & Prénom]
- **Étudiant 3** : [Nom & Prénom]

---

## 🏗️ Architecture Globale des Microservices

Tous les microservices s'enregistrent auprès du serveur de découverte Eureka (`http://localhost:8762`). L'API Gateway (`http://localhost:8085`) sert de **point d'entrée unique** sécurisé et performant pour les clients web et mobiles, assurant le routage dynamique, l'équilibrage de charge, la tolérance aux pannes et l'agrégation de la documentation d'API.

```
                      +-----------------------------+
                      | Client HTTP / Postman / UI  |
                      +--------------+--------------+
                                     |  (port 8085)
                                     v
                      +-----------------------------+
                      |   Spring Cloud API Gateway   | <-----+
                      +--------------+--------------+       |
                                     |                      | Résolution
                 +-------------------+-------------------+  | dynamique
                 | (Load Balancing dynamique lb://)      |  | d'instances
                 v                   v                   v  |
         +---------------+   +---------------+   +----------------+
         | CANDIDAT      |   | JOB           |   | EUREKA SERVER  |
         | (8081 & 8091) |   | (port 8082)   |   | (port 8762)    |
         +---------------+   +---------------+   +----------------+
                 |                   |
                 v                   v
         +---------------+   +---------------+
         | MEETING       |   | NOTIFICATION  |
         | (port 8083)   |   | (port 8084)   |
         +---------------+   +---------------+
```

| Composant / Microservice | Technologie | Port(s) | Nom Eureka | Rôle & Fonctionnalités |
|---|---|---|---|---|
| **API Gateway** | Spring Cloud Gateway (WebFlux / Netty) | `8085` | `GATEWAY` | Point d'entrée unique, Routage dynamique, Load Balancing, Swagger unifié, Circuit Breaker |
| **Eureka Server** | Spring Boot Netflix Eureka Server | `8762` | `EUREKA` | Registre de découverte de services & Dashboard interactif |
| **Candidat** | Spring Boot + JPA / H2 | `8081`, `8091` | `CANDIDAT` | Gestion des candidats & adresses (2 instances pour Load Balancing) |
| **Job** | Spring Boot + JPA / MariaDB | `8082` | `JOB` | Gestion des offres d'emploi avec base relationnelle |
| **Candidature** | Spring Boot + MySQL | `8089` | `CANDIDATURE` | Gestion des postulations |
| **Meeting** | Node.js / Express | `8083` | `MEETING` | Microservice de planification de réunions |
| **Notification** | Python / FastAPI | `8084` | `NOTIFICATION` | Microservice de notification asynchrone |

---

## 🚪 Atelier 6 : Implémentation « API Gateway »

### 1. Pourquoi une API Gateway ?
L'API Gateway résout les problématiques majeures des architectures microservices :
- **Point d'entrée unique** : Masque la topologie interne du réseau et évite aux clients d'avoir à connaître les adresses IP et ports de chaque microservice.
- **Découplage et Routage dynamique** : Grâce à Eureka, la Gateway découvre dynamiquement les instances sans nécessiter de configuration d'adresses IP en dur.
- **Équilibrage de charge (Client-Side Load Balancing)** : Répartit intelligemment le trafic entre plusieurs réplicas d'un même microservice.
- **Résilience (Circuit Breaker)** : Isole les pannes en fournissant une réponse dégradée (*fallback*) sans bloquer la chaîne d'appels.
- **Documentation unifiée** : Centralise tous les contrats OpenAPI / Swagger sous un même portail.

---

### 2. Configuration du Routage Dynamique (`application.yml`)

Spring Cloud Gateway utilise le protocole `lb://<SERVICE-NAME>` pour résoudre automatiquement les instances via Eureka :

```yaml
server:
  port: 8085

spring:
  application:
    name: gateway
  cloud:
    gateway:
      routes:
        # Agrégation OpenAPI / Swagger
        - id: CANDIDAT-DOCS
          uri: lb://candidat
          predicates:
            - Path=/candidat/v3/api-docs
          filters:
            - RewritePath=/candidat/v3/api-docs, /v3/api-docs

        - id: JOB-DOCS
          uri: lb://job
          predicates:
            - Path=/jobs/v3/api-docs
          filters:
            - RewritePath=/jobs/v3/api-docs, /v3/api-docs

        - id: MEETING-DOCS
          uri: lb://meeting
          predicates:
            - Path=/meeting/v3/api-docs
          filters:
            - RewritePath=/meeting/v3/api-docs, /v3/api-docs

        - id: NOTIFICATION-DOCS
          uri: lb://notification
          predicates:
            - Path=/notification/v3/api-docs
          filters:
            - RewritePath=/notification/v3/api-docs, /v3/api-docs

        # Routes Métier avec Load Balancing dynamique
        - id: CANDIDAT
          uri: lb://candidat
          predicates:
            - Path=/candidat/**
          filters:
            - name: CircuitBreaker
              args:
                name: candidatCB
                fallbackUri: forward:/fallback/candidat

        - id: JOB
          uri: lb://job
          predicates:
            - Path=/jobs/**

        - id: MEETING
          uri: lb://meeting
          predicates:
            - Path=/api/meetings/**

        - id: NOTIFICATION
          uri: lb://notification
          predicates:
            - Path=/api/notifications/**

eureka:
  client:
    service-url:
      defaultZone: http://localhost:8762/eureka/
    register-with-eureka: true
    fetch-registry: true
```

#### Différence entre routage statique et routage dynamique :
- **Routage statique** (`uri: http://localhost:8081`) : L'adresse IP et le port sont fixés dans la configuration. Si l'instance change d'adresse, tombe ou si de nouvelles instances sont ajoutées, la Gateway ne peut pas s'adapter.
- **Routage dynamique** (`uri: lb://candidat`) : La Gateway interroge le registre Eureka pour obtenir la liste à jour des instances saines associées au nom logique `candidat`, puis distribue automatiquement la charge.

---

### 3. Réponses aux Questions de l'Atelier (Partie 3)

#### Question 2.b : Quel est l'algorithme de Load Balancing utilisé par défaut par Spring Cloud Gateway ?
L'algorithme utilisé par défaut par **Spring Cloud LoadBalancer** (qui remplace l'ancien Netflix Ribbon déprécié) est le **Round Robin** (implémenté par la classe `RoundRobinLoadBalancer`).

**Fonctionnement** :
Il utilise un compteur atomique (`AtomicInteger`) modulo le nombre d'instances saines disponibles afin de distribuer les requêtes de manière équitable et séquentielle :
`Instance 1 -> Instance 2 -> Instance 1 -> Instance 2 -> ...`

---

#### Question 3 : Autres algorithmes de Load Balancing et configuration de `RandomLoadBalancer`

##### Panorama des algorithmes de Load Balancing :
1. **Round Robin (défaut)** : Distribution séquentielle simple et prévisible, idéale lorsque toutes les machines disposent de ressources homogènes.
2. **Random Load Balancer (Aléatoire)** : Sélection pseudo-aléatoire uniforme parmi les instances enregistrées. Particulièrement efficace dans les clusters à haute volumétrie sans biais d'état.
3. **Weighted Response Time / Latency-Based** : Priorise les serveurs ayant le temps de réponse moyen le plus faible.
4. **Least Connections / Least Requests** : Oriente la nouvelle requête vers le serveur ayant le plus faible nombre de connexions actives.

##### Configuration du `RandomLoadBalancer` pour le service `candidat` :
Afin d'appliquer l'algorithme aléatoire **uniquement** sur le microservice `candidat` sans altérer le comportement par défaut des autres microservices, nous utilisons l'annotation `@LoadBalancerClient` :

**Classe de configuration dédiée** :
```java
package com.example.gatway.config;

import org.springframework.cloud.client.ServiceInstance;
import org.springframework.cloud.loadbalancer.core.RandomLoadBalancer;
import org.springframework.cloud.loadbalancer.core.ReactorLoadBalancer;
import org.springframework.cloud.loadbalancer.core.ServiceInstanceListSupplier;
import org.springframework.cloud.loadbalancer.support.LoadBalancerClientFactory;
import org.springframework.context.annotation.Bean;
import org.springframework.core.env.Environment;

public class CandidatLoadBalancerConfig {

    @Bean
    public ReactorLoadBalancer<ServiceInstance> randomLoadBalancer(
            Environment environment,
            LoadBalancerClientFactory loadBalancerClientFactory) {
        String name = environment.getProperty(LoadBalancerClientFactory.PROPERTY_NAME);
        return new RandomLoadBalancer(
                loadBalancerClientFactory.getLazyProvider(name, ServiceInstanceListSupplier.class),
                name
        );
    }
}
```

**Déclaration sur la classe principale** :
```java
@SpringBootApplication
@EnableDiscoveryClient
@LoadBalancerClient(name = "candidat", configuration = CandidatLoadBalancerConfig.class)
public class GatwayApplication {
    public static void main(String[] args) {
        SpringApplication.run(GatwayApplication.class, args);
    }
}
```

##### Preuve d'exécution extraite des logs de la Gateway :
En envoyant une série de requêtes consécutives vers `http://localhost:8085/candidat`, l'inspection des traces Netty / LoadBalancer montre clairement une séquence aléatoire (non séquentielle) entre les ports `8081` et `8091` :

```text
2026-11-27T10:20:46.174+01:00 DEBUG [gateway] r.netty.http.client.HttpClientConnect : [a456ade4-2, L:/169.254.135.191:57687 - R:/169.254.135.191:8091] Handler is being applied: {uri=http://169.254.135.191:8091/candidat, method=GET}
2026-11-27T10:20:46.244+01:00 DEBUG [gateway] r.netty.http.client.HttpClientConnect : [a456ade4-3, L:/169.254.135.191:57687 - R:/169.254.135.191:8091] Handler is being applied: {uri=http://169.254.135.191:8091/candidat, method=GET}
2026-11-27T10:20:46.334+01:00 DEBUG [gateway] r.netty.http.client.HttpClientConnect : [4d025ba9-3, L:/169.254.135.191:56731 - R:/169.254.135.191:8081] Handler is being applied: {uri=http://169.254.135.191:8081/candidat, method=GET}
2026-11-27T10:20:46.408+01:00 DEBUG [gateway] r.netty.http.client.HttpClientConnect : [4d025ba9-4, L:/169.254.135.191:56731 - R:/169.254.135.191:8081] Handler is being applied: {uri=http://169.254.135.191:8081/candidat, method=GET}
2026-11-27T10:20:46.475+01:00 DEBUG [gateway] r.netty.http.client.HttpClientConnect : [4d025ba9-5, L:/169.254.135.191:56731 - R:/169.254.135.191:8081] Handler is being applied: {uri=http://169.254.135.191:8081/candidat, method=GET}
2026-11-27T10:20:46.573+01:00 DEBUG [gateway] r.netty.http.client.HttpClientConnect : [a456ade4-4, L:/169.254.135.191:57687 - R:/169.254.135.191:8091] Handler is being applied: {uri=http://169.254.135.191:8091/candidat, method=GET}
```
*Séquence observée* : **8091 -> 8091 -> 8081 -> 8081 -> 8081 -> 8091**, confirmant le comportement stochastique du `RandomLoadBalancer`.

---

### 4. Portail Swagger UI Unifié & Collection Postman (Partie 4)

#### Portail Swagger UI Unifié
Grâce à `springdoc-openapi-starter-webflux-ui` et aux routes de réécriture, l'ensemble des définitions OpenAPI des microservices est agrégé sur une interface unique accessible sur `http://localhost:8085/swagger-ui.html`. Un menu déroulant permet de basculer instantanément entre :
- **Candidat** (`/candidat/v3/api-docs`)
- **Job** (`/jobs/v3/api-docs`)
- **Meeting** (`/meeting/v3/api-docs`)
- **Notification** (`/notification/v3/api-docs`)

![Portail Swagger UI Unifié Gateway](swagger-gateway.png)

#### Collection Postman
Une collection complète de tests prête à l'emploi est fournie à la racine du projet :
- Fichier : **`Atelier-API-Gateway.postman_collection.json`**
- Contient des requêtes préconfigurées pour tous les services à travers la Gateway (`/candidat`, `/jobs`, `/api/meetings/hello`, `/api/notifications/hello`, `/fallback/candidat`, ainsi que tous les endpoints `/v3/api-docs`).

---

### 5. Bonus : Tolérance aux pannes avec Circuit Breaker Resilience4j

Le filtre `CircuitBreaker` est activé sur la route `CANDIDAT` :
- En cas de panne ou d'indisponibilité de toutes les instances candidat, la Gateway redirige automatiquement la requête vers le contrôleur réactif de repli `FallbackController` (`/fallback/candidat`).
- Réponse retournée au client :
  ```json
  {
    "message": "Service Candidat temporairement indisponible",
    "degraded": true
  }
  ```

---

## 🔗 Atelier : Communication Synchrone Inter-Microservices avec OpenFeign (Job et Candidat)

### 1. Objectif & Principe d'OpenFeign
**OpenFeign** est un client HTTP déclaratif pour Java qui simplifie et abstrait les appels HTTP REST entre microservices. Au lieu d'instancier manuellement un `RestTemplate` ou `WebClient`, le développeur déclare une simple interface Java annotée avec `@FeignClient`, et Spring Cloud génère dynamiquement l'implémentation proxy au runtime.

---

### 2. Configuration & Dépendance
Ajout de la dépendance dans `candidat/pom.xml` :
```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-openfeign</artifactId>
</dependency>
```

Activation sur la classe principale `CandidatApplication.java` :
```java
@EnableDiscoveryClient
@EnableFeignClients
@SpringBootApplication
public class CandidatApplication { ... }
```

---

### 3. Scénario 1 : Consultation des Jobs depuis le Service Candidat

#### a. Classe DTO `JobDTO` (dans `candidat`)
Objet de transfert de données sans persistance dans la base Candidat :
```java
public class JobDTO {
    private Long id;
    private String name;
    private boolean available;
    // Constructeurs, getters et setters
}
```

#### b. Client Feign `JobClient`
Interface déclarant les endpoints REST cibles exposés par le microservice Job :
```java
@FeignClient(name = "job-service", url = "http://localhost:8082")
public interface JobClient {
    @GetMapping("/api/jobs")
    List<JobDTO> findAll();

    @GetMapping("/api/jobs/{id}")
    JobDTO findById(@PathVariable("id") Long id);
}
```

#### c. Endpoints exposés dans `CandidateController`
- `GET /api/candidates/jobs` : Récupère la liste de tous les jobs depuis le microservice Job.
- `GET /api/candidates/jobs/{id}` : Récupère les détails d'un job par son identifiant.

**Test Validé (Scénario 1)** :
```bash
curl.exe -i http://localhost:8081/api/candidates/jobs/1
```
*Réponse HTTP 200 OK* :
```json
{
  "id": 1,
  "name": "Java Spring Boot Developer",
  "available": true
}
```

---

### 4. Scénario 2 : Gestion des Jobs Favoris d'un Candidat

#### a. Modification de l'entité `Candidate`
Ajout d'une collection d'identifiants simples gérée par JPA via `@ElementCollection` (table jointe `candidate_favorite_jobs`) évitant de dupliquer les objets Job dans la base Candidat :
```java
@ElementCollection
private Set<Long> favoriteJobs = new HashSet<>();

public Set<Long> getFavoriteJobs() { return favoriteJobs; }
public void setFavoriteJobs(Set<Long> favoriteJobs) { this.favoriteJobs = favoriteJobs; }
```

#### b. Logique Métier dans `CandidateService`
- **`saveFavoriteJob(Long candidateId, Long jobId)`** : Vérifie l'existence du candidat, ajoute le `jobId` à l'ensemble `favoriteJobs` et persiste la mise à jour.
- **`getFavoriteJobs(Long candidateId)`** : Récupère les `jobId` du candidat et utilise `jobServiceClient.findById(jobId)` via stream pour reconstituer la liste des `JobDTO`.

#### c. Gestion des Exceptions avec `FeignException.NotFound`
Dans `CandidateController` :
```java
@PostMapping("/{id}/favorite-jobs/{jobId}")
public ResponseEntity<String> saveFavoriteJob(
        @PathVariable("id") Long id,
        @PathVariable("jobId") Long jobId) {
    try {
        candidateService.getJobById(jobId);
    } catch (FeignException.NotFound ex) {
        return ResponseEntity.status(HttpStatus.NOT_FOUND)
                .body("Job not found with ID: " + jobId);
    }
    candidateService.saveFavoriteJob(id, jobId);
    return ResponseEntity.ok("Job saved as favorite successfully.");
}

@GetMapping("/{id}/favorite-jobs")
public List<JobDTO> getFavoriteJobs(@PathVariable("id") Long id) {
    return candidateService.getFavoriteJobs(id);
}
```

#### d. Résultats des Tests (Scénario 2) :
1. **Ajout d'un job favori valide** :
   ```bash
   curl.exe -i -X POST http://localhost:8081/api/candidates/1/favorite-jobs/2
   ```
   *Réponse* : `HTTP/1.1 200 OK` ➔ `"Job saved as favorite successfully."`

2. **Tentative d'ajout d'un job inexistant (ex: ID 999)** :
   ```bash
   curl.exe -i -X POST http://localhost:8081/api/candidates/1/favorite-jobs/999
   ```
   *Réponse* : `HTTP/1.1 404 NOT FOUND` ➔ `"Job not found with ID: 999"` (interception propre de `FeignException.NotFound`).

3. **Récupération des jobs favoris du candidat 1** :
   ```bash
   curl.exe -i http://localhost:8081/api/candidates/1/favorite-jobs
   ```
   *Réponse* : `HTTP/1.1 200 OK` :
   ```json
   [
     {"id": 1, "name": "Java Spring Boot Developer", "available": true},
     {"id": 2, "name": "Angular Developer", "available": true}
   ]
   ```

---

## 🐇 Workshop : Communication Asynchrone entre Micro-services avec RabbitMQ (Job et Candidat)

### 1. Objectif & Architecture Asynchrone
Mettre en œuvre une communication **asynchrone** basée sur des événements entre les microservices `Job` (Producteur) et `Candidat` (Consommateur) via le broker **RabbitMQ** :
- Lorsqu'une nouvelle offre d'emploi est créée via `POST /api/jobs` et sauvegardée dans MySQL, `JobService` demande à `JobProducer` de publier un message texte dans la file **`jobQueue`**.
- Le microservice `Candidat` écoute en continu `jobQueue` via `@RabbitListener` (`JobConsumer`) et affiche une notification dans sa console, sans aucun appel REST direct entre les deux services.

```
[Client] --POST /api/jobs--> [Job MS (8082)] --save--> [MySQL]
                                    |
                          convertAndSend("jobQueue")
                                    v
                         [RabbitMQ Broker (5672)]
                                    |
                           @RabbitListener
                                    v
                        [Candidat MS (8081)] --> Console: NOUVELLE NOTIFICATION
```

---

### 2. Configuration Spring AMQP (dans `Job` et `Candidat`)
1. **Dépendance Maven (`pom.xml`)** :
   ```xml
   <dependency>
       <groupId>org.springframework.boot</groupId>
       <artifactId>spring-boot-starter-amqp</artifactId>
   </dependency>
   ```
2. **Propriétés AMQP (`application.properties`)** :
   ```properties
   spring.rabbitmq.host=localhost
   spring.rabbitmq.port=5672
   spring.rabbitmq.username=guest
   spring.rabbitmq.password=guest
   ```

---

### 3. Implémentation Côté Consommateur (`Candidat`) & Producteur (`Job`)

- **Déclaration de la queue durable** (`com.awd.candidat.config.RabbitMQConfig`) :
  - Constante `JOB_QUEUE = "jobQueue"`
  - Bean `@Bean public Queue jobQueue() { return new Queue(JOB_QUEUE, true); }`
- **Consommateur** (`com.awd.candidat.consumer.JobConsumer`) :
  - Méthode `recevoirNotification(String message)` annotée `@RabbitListener(queues = RabbitMQConfig.JOB_QUEUE)` affichant `NOUVELLE NOTIFICATION` et le contenu du message.
- **Producteur** (`com.awd.job.producer.JobProducer`) :
  - Injection de `RabbitTemplate` et appel à `rabbitTemplate.convertAndSend("jobQueue", message)`.
- **Intégration dans `JobService.create(JobRequest)`** :
  - Après `jobRepository.save(job)`, construction de `"Nouvelle offre disponible : " + savedJob.getName()` et appel à `jobProducer.envoyerNotification(message)`.

---

### 4. Procédure de Démarrage et Test sur Windows
1. **Installer & Démarrer RabbitMQ** :
   - Installer **Erlang/OTP** puis **RabbitMQ Server**.
   - Activer le plugin de gestion web : `rabbitmq-plugins enable rabbitmq_management`
   - Démarrer le service : `rabbitmq-service start`
   - Console d'administration web : [http://localhost:15672](http://localhost:15672) (`guest` / `guest`).
2. **Démarrer dans l'ordre** :
   `RabbitMQ` ➔ `Eureka Server (8762)` ➔ `Candidat MS (8081)` ➔ `Job MS (8082)`.
3. **Créer un Job (`POST http://localhost:8082/api/jobs`)** :
   ```json
   {
     "name": "Développeur Java",
     "description": "Développement de microservices",
     "available": true,
     "date": "2026-11-16",
     "categoryId": 1
   }
   ```
4. **Résultats attendus** :
   - **Console Job** : `Notification envoyée à RabbitMQ : Nouvelle offre disponible : Développeur Java`
   - **Console Candidat** : bannière `NOUVELLE NOTIFICATION` avec `Nouvelle offre disponible : Développeur Java`.
   - **Test asynchrone (offline consumer)** : arrêter `Candidat`, créer un job, observer le message `Ready = 1` dans `Queues and Streams > jobQueue` sur `http://localhost:15672`, puis redémarrer `Candidat` pour voir le message consommé immédiatement.

---

## 🔬 Observabilité avec Spring Boot Actuator (Atelier 1)

### 1. Configuration Actuator (`application.properties`)
```properties
management.endpoints.web.exposure.include=health,info,metrics
management.endpoint.health.show-details=always
eureka.client.healthcheck.enabled=true
management.info.env.enabled=true

info.app.name=candidat
info.app.version=1.0.0
info.app.description=Microservice de gestion des candidats
info.app.team=Equipe AWD
```

### 2. Réponses aux questions Actuator & Metrics
1. **Nombre de requêtes HTTP traitées (COUNT)** :
   - Endpoint : `http://localhost:8081/actuator/metrics/http.server.requests`
   - La métrique `COUNT` reflète le nombre d'appels HTTP interceptés.
2. **Durée maximale (MAX)** :
   - Indique la latence la plus élevée enregistrée (en secondes).
3. **Filtre par code HTTP 200** :
   - `http://localhost:8081/actuator/metrics/http.server.requests?tag=status:200`

### 3. Comportement en cas de coupure MySQL (Job)
- Si MariaDB/MySQL s'arrête, `http://localhost:8082/actuator/health` retourne `{"status": "DOWN", "components": {"db": {"status": "DOWN"}}}`.
- Eureka marque l'instance en `DOWN` et la retire de la rotation, préservant la résilience globale du cluster.

---

## 📸 Galerie des Captures d'Écran

### 1. Portail Swagger UI Unifié (API Gateway 8085)
![Swagger Gateway](swagger-gateway.png)

### 2. Dashboard Eureka avec tous les microservices et liens `/info`
![Dashboard Eureka Actuator](backend/backend/eureka-dashboard-actuator.png)

### 3. Endpoint `/actuator/info` (Candidat)
![Candidat Info](backend/backend/candidat-info.png)

### 4. Endpoint `/actuator/health` avec composant MySQL (Job)
![Job Health](backend/backend/job-health.png)

### 5. Endpoint `/info` (Meeting - Node.js)
![Meeting Info](backend/backend/meeting-info.png)

### 6. Endpoint `/info` (Notification - Python)
![Notification Info](backend/backend/notification-info.png)

---

## 🚀 Guide de Démarrage Complet

Suivez ces étapes pour lancer l'ensemble de l'écosystème :

1. **Base de données MariaDB / MySQL** (port 3306) :
   Lancer le service MySQL sous XAMPP (avec la base `job_db`).

2. **Serveur Eureka** (port 8762) :
   ```powershell
   cd backend/backend/eureka
   ./mvnw spring-boot:run
   ```

3. **Microservice Candidat** (Instance 1 sur 8081, Instance 2 sur 8091) :
   ```powershell
   # Instance 1 :
   java -jar backend/backend/microservices/candidat/target/candidat-0.0.1-SNAPSHOT.jar --server.port=8081
   # Instance 2 (pour tester le Load Balancing) :
   java -jar backend/backend/microservices/candidat/target/candidat-0.0.1-SNAPSHOT.jar --server.port=8091
   ```

4. **Microservice Job** (port 8082) :
   ```powershell
   java -jar backend/backend/microservices/job/target/job-0.0.1-SNAPSHOT.jar --server.port=8082
   ```

5. **Microservice Meeting** (port 8083) :
   ```powershell
   cd backend/backend/microservices/meeting
   npm install
   npm start
   ```

6. **Microservice Notification** (port 8084) :
   ```powershell
   cd backend/backend/microservices/notification
   pip install -r requirements.txt
   python -m uvicorn app.main:app --host 0.0.0.0 --port 8084
   ```

7. **API Gateway** (port 8085) :
   ```powershell
   cd backend/backend/gatway
   ./mvnw spring-boot:run
   ```

### Accès Rapides :
- **Swagger UI Unifié** : [http://localhost:8085/swagger-ui.html](http://localhost:8085/swagger-ui.html)
- **Dashboard Eureka** : [http://localhost:8762](http://localhost:8762)
- **API Candidats via Gateway** : [http://localhost:8085/candidat](http://localhost:8085/candidat)
- **API Jobs via Gateway** : [http://localhost:8085/jobs](http://localhost:8085/jobs)
- **API Meeting via Gateway** : [http://localhost:8085/api/meetings/hello](http://localhost:8085/api/meetings/hello)
- **API Notification via Gateway** : [http://localhost:8085/api/notifications/hello](http://localhost:8085/api/notifications/hello)
