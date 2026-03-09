# CLAUDE.md — DO288-apps Repository Guide

This file provides AI assistants with context about this repository's structure, conventions, and workflows.

## Repository Overview

**DO288-apps** is a collection of sample containerized applications for the Red Hat **DO288** course (*Developing with Red Hat OpenShift*). Students fork this repository into their personal GitHub accounts to complete course exercises.

- **Platform target**: OpenShift 4.x / Kubernetes
- **Scope**: Each top-level subdirectory is a **standalone, independent** example application — do not assume shared dependencies across them
- **Course nature**: Many files contain intentional `//TODO:` placeholders that students fill in as exercises — preserve these unless the user explicitly asks to complete them

---

## Repository Structure

### Hello-World / Basic Examples

| Directory | Language | Purpose |
|-----------|----------|---------|
| `hello-java` | Java | S2I binary build demo — downloads pre-built JAR from GitHub releases |
| `hello-world-nginx` | HTML | Nginx-based static web server using UBI8 with sed config transformation |
| `nodejs-helloworld` | Node.js | Minimal Node.js HTTP server |
| `go-hello` | Go | Simple Go HTTP server |
| `html-helloworld` | HTML | Static HTML files only |
| `php-helloworld` | PHP | PHP with Apache (S2I) |
| `php-hello-dockerfile` | PHP | PHP with Apache using a Dockerfile |
| `php-scale` | PHP | PHP app demonstrating horizontal scaling |
| `ubi-echo` | Bash | UBI container running an echo loop |
| `ubi-info` | Bash | UBI container showing system info (hostname, memory, mounts) |
| `ubi-sleep` | Bash | UBI container running a sleep loop |

### Full-Stack Applications

| Directory | Language/Stack | Purpose |
|-----------|---------------|---------|
| `books` | Node.js + Express | REST API with Mocha tests and Jenkins pipeline |
| `movies` | Java + Spring Boot 2.1.6 | REST API with Maven, PMD analysis, Jenkins pipeline |
| `quip` | Java + WildFly Swarm 2.1.0 | Microprofile-based microservice |
| `quotes` | PHP | Simple PHP application |
| `todo-single` | Node.js + Nginx | Full-stack todo app in a single container |
| `todo-backend` | Node.js + Restify + MySQL | RESTful API backend (Sequelize ORM) |
| `todo-frontend` | Nginx + Angular/React | Frontend with Nginx reverse proxy; uses `BACKEND_HOST` env var |
| `todo-api-micro` | Java + Thorntail + MySQL | Microservice version with JPA/EJB datasource |

### Infrastructure & Build Demonstrations

| Directory | Purpose |
|-----------|---------|
| `s2i-scripts` | Custom S2I assemble/run scripts for Apache httpd24 |
| `app-config` | Demonstrates ConfigMap and Secret mounting |
| `build-app` | Build process examples |
| `container-build` | Container build demos using a `quay.io/redhattraining/httpd-parent` base image |
| `nexus3` | Nexus Repository Manager 3 container (uses Chef Solo) |
| `probes` | Health check and readiness probe patterns (`/healthz`, `/ready` endpoints) |
| `post-commit` | Git post-commit hook examples |
| `trigger-builds` | OpenShift build trigger demonstrations |
| `simple-pipeline` | Skeleton Jenkinsfile template for learning |
| `java-serverhost` | Java server hosting example (Thorntail) |
| `micro-java` | Thorntail 2.4.0 microservice with CDI + JAX-RS + Fabric8 Maven plugin |

---

## Technology Stack

### Languages & Frameworks
- **Java**: Spring Boot 2.1.6 (`movies`), Thorntail 2.4.0 (`micro-java`), WildFly Swarm 2.1.0 (`quip`), Thorntail with JPA/EJB (`todo-api-micro`)
- **JavaScript/Node.js**: Express (`books`), Restify (`todo-backend`, `todo-single`)
- **Go**: Standard `net/http` package (`go-hello`)
- **PHP**: Standard PHP with Apache
- **Bash**: Shell scripts for S2I, UBI containers

### Build Tools
- **Maven** — all Java projects; uses `settings.xml` to point at Nexus mirror
- **npm** — all Node.js projects
- **Docker/Podman** — container builds

### Databases
- **MySQL** — used by `todo-backend`, `todo-single`, `todo-api-micro` via Sequelize (Node.js) or JDBC/JPA (Java)

### Web Servers
- **Nginx** — `hello-world-nginx`, `todo-frontend`, `todo-single`
- **Apache httpd24** — S2I builder image (`s2i-scripts`)
- **Node.js HTTP** — `probes`, `books`, `nodejs-helloworld`

### Base Images (Red Hat Registry)
```
registry.access.redhat.com/ubi8:8.0
registry.access.redhat.com/ubi8/ubi:8.0
quay.io/redhattraining/httpd-parent
```

---

## OpenShift Container Conventions

Every Dockerfile in this repo follows these rules — maintain them in any new containers:

1. **Port 8080** — Always expose 8080, not 80 (OpenShift requires non-privileged ports)
2. **Non-root user** — Run as `nginx`, `wildfly`, or UID `1001`
3. **OpenShift random UID compatibility** — Fix group write permissions so the random UID OpenShift assigns can still write:
   ```dockerfile
   RUN chgrp -R nginx /var/log/nginx /run/nginx.pid
   RUN chmod -R g+rwx /var/log/nginx /run/nginx.pid
   ```
4. **UBI8 base images** — Use Red Hat Universal Base Images from the Red Hat registry
5. **LABEL metadata** — Include `version`, `description`, `creationDate`, `updatedDate` labels
6. **Environment variables for config** — Use env vars for runtime customization:
   - `BACKEND_HOST` — backend service address for frontend containers
   - `JAVA_OPTIONS` — JVM flags (e.g., `-Xmx512m`)
   - `APP_MSG` — application-level message injection

---

## Build Workflows

### Java (Maven)
```bash
# From the app directory (e.g., movies/)
mvn -s settings.xml -B clean compile          # Compilation check
mvn -s settings.xml -B clean test             # Unit tests
mvn -s settings.xml -B clean pmd:check        # Static analysis (PMD)
mvn -s settings.xml -B clean package -DskipTests=true  # Build fat JAR
```

> **Note**: `settings.xml` configures a Nexus mirror at `nexus-common.apps.cluster.domain.example.com`. This is a course-specific server and won't be available outside the course environment. For local builds, omit `-s settings.xml` to use Maven Central.

### Node.js (npm)
```bash
# From the app directory (e.g., books/)
npm config set registry <nexus-url>   # Course env only
npm install
npm test
npm run lint
```

### Docker/Podman
```bash
docker build -f Dockerfile -t <image-tag> .
podman build -f Dockerfile -t <image-tag> .
```

### S2I (Source-to-Image)
Custom scripts live in `.s2i/bin/`:
- **`assemble`** — Copies HTML source, generates a build-timestamp `info.html`, copies custom httpd config from `httpd-cfg/` directory
- **`run`** — Sources httpd container scripts and starts httpd with debug logging

```bash
# Build an S2I image locally (requires s2i CLI)
s2i build . <builder-image> <output-image>
```

---

## CI/CD Pipelines (Jenkins)

### Jenkinsfile Locations
| File | App | Pipeline Type |
|------|-----|--------------|
| `movies/Jenkinsfile` | movies | Maven/Java |
| `books/jenkins/Jenkinsfile` | books | Node.js/npm |
| `simple-pipeline/Jenkinsfile` | — | Skeleton/template |

### Pipeline Stage Pattern
Both production pipelines follow this pattern:

1. **Install/Compile** — `npm install` or `mvn compile`
2. **Unit Tests** — `npm test` or `mvn test`
3. **Static Analysis** — ESLint (`npm run lint`) or PMD (`mvn pmd:check`)
4. **Package** — Build deployable artifact (fat JAR or npm app)
5. **DEV Deploy** — `oc new-app` / `oc new-build` in dev project
6. **Wait for DEV** — Watch `dc` rollout until pod is `Running`
7. **Manual Gate** — `input message: "Promote to Staging?"` (60-minute timeout)
8. **Tag Image** — `oc tag <app>:latest <app>:stage` into staging project
9. **STAGE Deploy** — `oc new-app` in staging project
10. **Wait for STAGE** — Watch rollout, print route URL

### Environment Variables in Jenkinsfiles
Students must customize these at the top of each Jenkinsfile:
```groovy
DEV_PROJECT   = "youruser-<app>-dev"    // Replace 'youruser'
STAGE_PROJECT = "youruser-<app>-stage"  // Replace 'youruser'
APP_GIT_URL   = "https://github.com/youruser/DO288-apps"  // Replace 'youruser'
NEXUS_SERVER  = "http://nexus-common.apps.cluster.domain.example.com/repository/<type>"
```

### `//TODO:` Markers
Jenkinsfiles contain intentional incomplete sections as course exercises. **Do not remove these** unless the user explicitly asks to complete a specific exercise step.

---

## Testing

### Node.js (`books`)
- **Framework**: Mocha + Chai + Chai-HTTP
- **Run**: `npm test` — binds to `IP=0.0.0.0 PORT=3030`
- **Lint**: `npm run lint` — ESLint with `airbnb-base` config (see `books/.eslintrc`)
- **Coverage**: NYC (nyc)
- **Test file pattern**: `tests/*_test.js`
- **CI reporter**: `mocha-junit-reporter` for Jenkins test result publishing

### Java (`movies`)
- **Framework**: Maven Surefire + JUnit
- **Code quality**: PMD with `failOnViolation=true`
- **Run**: `mvn -s settings.xml -B clean test`
- **Full quality gate**: compile → test → pmd:check → package

---

## Key Files Reference

| File | Purpose |
|------|---------|
| `movies/settings.xml` | Maven Nexus mirror configuration |
| `movies/Jenkinsfile` | Java CI/CD pipeline |
| `books/jenkins/Jenkinsfile` | Node.js CI/CD pipeline |
| `books/.eslintrc` | ESLint config (airbnb-base) |
| `s2i-scripts/.s2i/bin/assemble` | Custom S2I build script |
| `s2i-scripts/.s2i/bin/run` | Custom S2I run script |
| `hello-world-nginx/nginxconf.sed` | Sed script: port 80→8080, stderr logging, remove `user` directive |
| `todo-frontend/nginx.conf` | Nginx with Perl module for `BACKEND_HOST` URL substitution |
| `todo-api-micro/src/main/resources/project-defaults.yml` | Thorntail MySQL datasource config using env vars |
| `.gitignore` | Java/Maven artifacts, IDE configs, Node.js `node_modules` |

---

## AI Assistant Notes

### Repo-Wide
- **Each directory is independent** — no shared `node_modules`, `target/`, or dependencies between apps
- **Training repo** — prioritize explaining concepts over optimizing code; these are teaching examples, not production code
- **Course exercises** — `//TODO:` in Jenkinsfiles and some source files are intentional; ask before completing them

### Java Projects
- Thorntail/WildFly Swarm is an older MicroProfile framework, now superseded by Quarkus — do not suggest upgrading unless the user asks
- `settings.xml` Nexus URL is course-infrastructure only; suggest omitting it for non-course Maven builds
- PMD is configured with `failOnViolation=true` — new Java code must pass PMD checks

### Node.js Projects
- ESLint uses `airbnb-base` rules — new code should follow these conventions
- Tests run on a fixed port (3030) — don't change this without updating test configs

### Containers
- Always maintain port 8080 (not 80) in any new Dockerfiles
- Always run as non-root
- Always fix group permissions for OpenShift random UID compatibility (`chgrp` + `chmod g+rwx`)
- Use UBI8 base images, not upstream Docker Hub images

### OpenShift CLI (`oc`)
- `oc` commands in Jenkinsfiles assume an authenticated OpenShift cluster session
- The `openshift.withCluster()` / `openshift.withProject()` DSL requires the Jenkins OpenShift Pipeline plugin
- Students need to replace `youruser-` prefixes in project names with their actual username

### Nexus Repository
- `nexus3/Dockerfile` is complex — it uses Chef Solo for installation and has OpenShift-specific permission fixes for random UID
- The course Nexus instance at `nexus-common.apps.cluster.domain.example.com` is only available within the course lab environment
