# Spring Cloud Config Server

A centralized configuration server for microservices, built with **Spring Boot** and **Spring Cloud Config**.

Microservices don't each keep their own configuration. They fetch it at startup from this server, which reads it from a Git repository. You can change configuration in one place, keep it under version control, and set different values for each environment (dev, qa, prod).

## Features

- **Centralized configuration**: one place for the properties of every client microservice.
- **Git-backed storage**: configuration files live in a Git repository, so every change has a history and can be reverted.
- **Per-environment profiles**: serve different values for `default`, `dev`, `qa`, `prod` and other profiles of the same application.
- **REST API**: configuration is exposed over HTTP as JSON, `.properties` or `.yml`.
- **Branch and label support**: serve configuration from a specific Git branch, tag or commit.
- **Spring Boot DevTools**: automatic restart during local development.
- **Docker support**: a multi-stage `Dockerfile` for building and running the server in a container.

## Tech stack

| Component            | Version    |
|----------------------|------------|
| Java                 | 8+ (Docker image runs on 17; also tested on 21) |
| Spring Boot          | 2.6.6      |
| Spring Cloud         | 2021.0.1   |
| Build tool           | Maven (wrapper included) |

## Project structure

```
spring-cloud-config-server/
├── Dockerfile
├── mvnw / mvnw.cmd                      # Maven wrapper
├── pom.xml
└── src
    ├── main
    │   ├── java/com/gagan/microservices/springcloudconfigserver
    │   │   └── SpringCloudConfigServerApplication.java   # @EnableConfigServer entry point
    │   └── resources
    │       └── application.properties                     # port, app name, Git URI
    └── test
        └── java/.../SpringCloudConfigServerApplicationTests.java
```

## Configuration

The server is configured in `src/main/resources/application.properties`:

```properties
spring.application.name=spring-cloud-config-server
server.port=8888
spring.cloud.config.server.git.uri=file:///Users/gaganichake/git/git-config-repo
```

| Property                              | Description                                             |
|---------------------------------------|---------------------------------------------------------|
| `spring.application.name`             | Name of this service.                                   |
| `server.port`                         | HTTP port. `8888` is the standard Config Server port.   |
| `spring.cloud.config.server.git.uri`  | Location of the Git repository that holds client configs. Can be a local `file://` path or a remote URL (`https://github.com/...`). |

> **Note:** the default Git URI points to a local clone of [git-config-repo](https://github.com/gaganichake/git-config-repo) on the author's machine. Change it to your own path or repository, or override it at runtime (see [Overriding the Git repository](#overriding-the-git-repository)).

## Getting started

### Prerequisites

- JDK 8 or later
- Git
- Docker (optional)

### 1. Create the configuration repository

The server needs a Git repository holding the configuration files of your client services. You can clone the existing one:

```bash
git clone https://github.com/gaganichake/git-config-repo.git
```

It contains:

| File                            | `minimum` | `maximum` |
|---------------------------------|-----------|-----------|
| `limits-service.properties`     | 2         | 998       |
| `limits-service-dev.properties` | 100       | 800       |
| `limits-service-qa.properties`  | 10        | 900       |

Or create your own from scratch:

```bash
mkdir -p ~/git-config-repo
cd ~/git-config-repo
git init

# Default configuration for a client application named "limits-service"
cat > limits-service.properties <<'EOF'
limits-service.minimum=2
limits-service.maximum=998
EOF

# Profile-specific overrides
printf "limits-service.minimum=100\nlimits-service.maximum=800\n" > limits-service-dev.properties
printf "limits-service.minimum=10\nlimits-service.maximum=900\n" > limits-service-qa.properties

git add .
git commit -m "Add limits-service configuration"
```

> Changes must be **committed** before the server can see them. Uncommitted edits in the working tree are not served.

#### File naming conventions

| File                                   | Served for                         |
|----------------------------------------|------------------------------------|
| `application.properties`               | Every application, every profile   |
| `{application}.properties`             | One application, default profile   |
| `{application}-{profile}.properties`   | One application, one profile       |

`.yml` files follow the same rules. More specific files override less specific ones.

### 2. Point the server at the repository

Edit `src/main/resources/application.properties`:

```properties
spring.cloud.config.server.git.uri=file:///absolute/path/to/git-config-repo
```

### 3. Build and run

Using the Maven wrapper:

```bash
./mvnw spring-boot:run
```

Or build a JAR and run it:

```bash
./mvnw clean package
java -jar target/spring-cloud-config-server-0.0.1-SNAPSHOT.jar
```

The server starts at `http://localhost:8888`.

### Overriding the Git repository

You can set the Git URI without editing the code, through a command-line argument:

```bash
java -jar target/spring-cloud-config-server-0.0.1-SNAPSHOT.jar \
  --spring.cloud.config.server.git.uri=https://github.com/<your-org>/<config-repo>.git
```

or an environment variable:

```bash
export SPRING_CLOUD_CONFIG_SERVER_GIT_URI=https://github.com/<your-org>/<config-repo>.git
./mvnw spring-boot:run
```

## Using the REST API

The server exposes configuration through these endpoints:

| Endpoint                                   | Description                                      |
|--------------------------------------------|--------------------------------------------------|
| `GET /{application}/{profile}`             | Configuration as JSON                            |
| `GET /{application}/{profile}/{label}`     | Configuration from a branch, tag or commit       |
| `GET /{application}-{profile}.properties`  | Merged configuration as a `.properties` file     |
| `GET /{application}-{profile}.yml`         | Merged configuration as YAML                     |
| `GET /{label}/{application}-{profile}.yml` | Merged YAML from a branch, tag or commit         |

### Examples

```bash
# Default profile
curl http://localhost:8888/limits-service/default

# dev profile (includes default values as a fallback)
curl http://localhost:8888/limits-service/dev

# From the "main" branch (the default label)
curl http://localhost:8888/limits-service/default/main

# Flattened .properties output
curl http://localhost:8888/limits-service-dev.properties
# limits-service.minimum: 100
# limits-service.maximum: 800

# YAML output
curl http://localhost:8888/limits-service-qa.yml
# limits-service:
#   minimum: '10'
#   maximum: '900'
```

Sample response for `/limits-service/dev`:

```json
{
  "name": "limits-service",
  "profiles": ["dev"],
  "label": null,
  "version": "ca82bddf0f008c5e10f02eedbae5859126c2d37d",
  "state": null,
  "propertySources": [
    {
      "name": "file:///Users/gaganichake/git/git-config-repo/limits-service-dev.properties",
      "source": { "limits-service.minimum": "100", "limits-service.maximum": "800" }
    },
    {
      "name": "file:///Users/gaganichake/git/git-config-repo/limits-service.properties",
      "source": { "limits-service.minimum": "2", "limits-service.maximum": "998" }
    }
  ]
}
```

Property sources are listed from highest to lowest priority. `version` is the Git commit the values came from.

## Connecting a client microservice

1. Add the Config Client dependency to the client service's `pom.xml`:

   ```xml
   <dependency>
       <groupId>org.springframework.cloud</groupId>
       <artifactId>spring-cloud-starter-config</artifactId>
   </dependency>
   ```

2. In the client's `application.properties`, set its name (this must match the file name in the config repository) and import config from the server:

   ```properties
   spring.application.name=limits-service
   spring.config.import=optional:configserver:http://localhost:8888
   spring.profiles.active=dev
   ```

3. Read the values in the client as usual, for example with `@Value` or `@ConfigurationProperties`:

   ```java
   @Component
   @ConfigurationProperties("limits-service")
   public class Configuration {
       private int minimum;
       private int maximum;
       // getters and setters
   }
   ```

When the client starts, it fetches `limits-service` configuration for the active profile from the Config Server.

## Running with Docker

The `Dockerfile` is a multi-stage build: the first stage compiles and tests the code with Maven on JDK 8, and the second runs the resulting `spring-cloud-config-server-0.0.1-SNAPSHOT.jar` on an Eclipse Temurin 17 JRE.

Build the image:

```bash
docker build -t spring-cloud-config-server .
```

Run it. A `file://` path on the host is not visible inside the container, so either mount the config repository as a volume:

```bash
docker run -p 8888:8888 \
  -v /Users/gaganichake/git/git-config-repo:/config-repo \
  -e SPRING_CLOUD_CONFIG_SERVER_GIT_URI=file:///config-repo \
  spring-cloud-config-server
```

or point the server at a remote repository:

```bash
docker run -p 8888:8888 \
  -e SPRING_CLOUD_CONFIG_SERVER_GIT_URI=https://github.com/<your-org>/<config-repo>.git \
  spring-cloud-config-server
```

## Running the tests

```bash
./mvnw test
```

The test suite checks that the Spring application context loads.

## Troubleshooting

| Problem | Likely cause and fix |
|---------|----------------------|
| `Cannot clone or checkout repository` at startup or on a request | The Git URI is wrong or the path does not exist. Check `spring.cloud.config.server.git.uri` and use an absolute path with `file:///` (three slashes). |
| New property values are not returned | The change has not been committed in the config repository. Run `git commit`. |
| The client gets no configuration | The client's `spring.application.name` doesn't match a file name in the config repository, or `spring.config.import` is missing. |
| `404` with `NoSuchLabelException: No such label: <branch>` | The branch, tag or commit in the URL doesn't exist in the config repository. The config repository's default branch is `main`; Spring Cloud 2021 uses `main` when no label is given. If your own config repository still uses `master`, set `spring.cloud.config.server.git.default-label=master`. |
| Log shows `The local repository is dirty or ahead of origin. Resetting it to origin/main.` | Harmless. The server serves from its own clone in a temp folder and resets that clone, never your repository. |
| Port 8888 already in use | Stop the other process, or start the server with `--server.port=<port>`. |
