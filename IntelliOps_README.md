# IntelliOps -- Agentic AI Enterprise Operations & Incident Resolution Platform

An AI-powered enterprise incident management platform built with **Java
17, Spring Boot, Spring AI, React, and PostgreSQL**. IntelliOps helps
developers and operations teams investigate application incidents,
analyze logs, identify potential root causes, and receive intelligent
resolution recommendations using AI-assisted workflows.

------------------------------------------------------------------------

## 1. Project Overview

Modern enterprise applications generate large volumes of application
logs, errors, and system events. Identifying the root cause of an
incident, understanding its impact, and determining the appropriate
resolution can require significant manual effort.

**IntelliOps** aims to simplify this process by combining traditional
backend engineering with Agentic AI capabilities.

The platform provides a centralized environment for incident tracking,
log ingestion, AI-assisted investigation, and resolution
recommendations.

Using Spring AI and tool-calling capabilities, the system can access
application investigation tools and use the available information to
support incident analysis.

The platform follows a human-in-the-loop approach: AI-generated
recommendations are advisory, and remediation is not automatically
executed.

## 2. Key Features

### Incident Management

-   Create and manage application incidents.
-   Track incident information and investigation status.
-   Maintain a centralized incident management workflow.
-   Organize incidents for easier investigation.

### Application Log Ingestion

-   Ingest application log information through backend APIs.
-   Support log-based incident investigation.
-   Use application log data as context for troubleshooting.
-   Help identify relevant error information.

### AI-Powered Root Cause Analysis

-   Analyze incident information using AI assistance.
-   Generate potential root-cause explanations.
-   Identify relevant error patterns from available context.
-   Provide structured investigation insights.

### Agentic AI and Tool Calling

-   Integrate Spring AI with the backend application.
-   Enable AI-assisted access to investigation tools.
-   Support tool-calling workflows for incident analysis.
-   Combine application data and AI reasoning to generate
    recommendations.

### Intelligent Resolution Recommendations

-   Generate suggested troubleshooting steps.
-   Provide possible resolution approaches.
-   Keep recommendations available for human review.
-   Avoid executing potentially risky remediation actions automatically.

### React Dashboard

-   Provide a centralized interface for incident information.
-   Display incident-related information.
-   Support interaction with the backend APIs.
-   Present AI-assisted investigation results.

### Automated Testing and CI

-   Include backend unit and integration testing foundations.
-   Use GitHub Actions for continuous integration.
-   Support a Docker-based development environment.

## 3. Technology Stack

  Category                Technologies
  ----------------------- --------------------------------------------
  Programming Language    Java 17
  Backend Framework       Spring Boot
  AI Integration          Spring AI
  AI Capabilities         LLM Integration, Tool Calling
  Frontend                React
  Database                PostgreSQL
  API Architecture        REST APIs
  Testing                 JUnit, Mockito
  Containerization        Docker, Docker Compose
  CI/CD                   GitHub Actions
  Development Practices   OOP, Layered Architecture, API Integration

## 4. System Architecture

IntelliOps follows a frontend-backend architecture with an AI
integration layer and a relational database.

``` text
             USER / OPERATIONS TEAM
                       |
                       v
              REACT DASHBOARD
                       |
                       v
               REST API LAYER
                       |
                       v
             SPRING BOOT BACKEND
                       |
          +------------+------------+
          |            |            |
          v            v            v
      INCIDENT      LOG DATA     AI SERVICE
     MANAGEMENT    MANAGEMENT        |
          |            |             v
          |            |         SPRING AI
          |            |             |
          |            |             v
          |            |       LLM INTEGRATION
          |            |             |
          |            |             v
          |            |       TOOL CALLING
          |            |             |
          +------------+-------------+
                       |
                       v
                 POSTGRESQL
                       |
                       v
             INVESTIGATION RESULTS
                       |
                       v
             RESOLUTION SUGGESTIONS
                       |
                       v
                 HUMAN REVIEW
```

### Architecture Components

**1. React Frontend**

Provides the user interface for accessing incident information and
viewing AI-assisted investigation results.

**2. Spring Boot Backend**

Handles business logic, REST API requests, incident management, log
processing, and integration with the AI layer.

**3. Spring AI Integration**

Connects the backend to AI capabilities and supports tool-calling
workflows for investigation tasks.

**4. PostgreSQL Database**

Stores application data, including incident-related information.

**5. AI Investigation Workflow**

Uses available application context and investigation tools to generate
potential root causes and resolution recommendations.

## 5. How It Works

The general incident investigation workflow is:

1.  **Incident Input:** Application incident information is submitted to
    the platform.
2.  **Log Ingestion:** Relevant application log information is provided
    through backend APIs.
3.  **Incident Processing:** The Spring Boot backend processes and
    organizes the available information.
4.  **AI Investigation:** The AI integration layer uses the incident
    context to support investigation.
5.  **Tool Calling:** Available investigation tools provide relevant
    information to the AI workflow.
6.  **Root Cause Analysis:** The platform generates possible
    explanations for the incident.
7.  **Resolution Suggestions:** AI-assisted troubleshooting
    recommendations are generated.
8.  **Human Review:** An engineer reviews the findings and decides what
    action to take.

## 6. Project Structure

The project is organized into separate frontend and backend components.

``` text
intelliops/
│
├── backend/
│   ├── src/
│   │   ├── main/
│   │   │   └── java/
│   │   │       └── ...
│   │   └── test/
│   │       └── ...
│   ├── pom.xml
│   └── ...
│
├── frontend/
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── ...
│
├── docker-compose.yml
├── .github/
│   └── workflows/
│       └── ...
│
├── README.md
└── ...
```

The backend contains the Java application, REST APIs, incident
management logic, AI integration, and tests.

The frontend contains the React dashboard, while Docker Compose and
GitHub Actions support development and CI workflows.

## 7. Getting Started

### Prerequisites

Install or prepare the following:

-   Java Development Kit 17
-   Maven
-   Node.js and npm
-   Docker Desktop
-   Git
-   PostgreSQL (if running the database separately)

An AI provider API key is optional for enabling the configured LLM
integration.

### Step 1: Clone the Repository

``` bash
git clone https://github.com/YOUR_USERNAME/intelliops-agentic-ai.git
```

Navigate into the project:

``` bash
cd intelliops
```

### Step 2: Configure Environment Variables

Configure the database connection and optional AI provider credentials
using the environment variables expected by the application.

For AI integration, configure your provider API key securely.

Example:

``` text
OPENAI_API_KEY=your_api_key_here
```

Do not commit API keys, passwords, or other secrets to GitHub.

### Step 3: Start the Application Using Docker

From the project root directory:

``` bash
docker compose up --build
```

This starts the services configured in Docker Compose.

### Step 4: Access the Application

Once the containers have started successfully, access the frontend and
backend using the ports configured in the project.

Refer to the Docker Compose configuration and application configuration
files for the actual port numbers and service addresses.

### Step 5: Stop the Application

``` bash
docker compose down
```

To remove the containers and associated volumes as well, review the
Docker Compose configuration before using:

``` bash
docker compose down -v
```

**Note:** The commands and environment configuration above should be
checked against the actual project files before running. The repository
is an initial MVP scaffold and has not yet been independently verified
as a complete production deployment.

## 8. AI Integration

The AI integration layer uses Spring AI to connect the Java backend with
supported language model capabilities.

The intended capabilities include:

-   Processing incident-related context.
-   Supporting AI-assisted investigation.
-   Using tool calling to access available application functionality.
-   Generating potential root causes.
-   Producing resolution recommendations.

The project also includes a deterministic fallback investigation path so
basic investigation functionality does not depend entirely on an active
LLM connection.

### Human-in-the-Loop Design

AI-generated results are treated as recommendations rather than
guaranteed solutions.

An engineer should validate the findings before implementing any
remediation.

## 9. Testing and Code Quality

The project includes foundations for backend testing and continuous
integration.

Testing technologies:

-   **JUnit:** Unit testing.
-   **Mockito:** Mocking dependencies.
-   **Integration Testing:** Testing interactions between application
    components.
-   **GitHub Actions:** Automated CI workflow.

Recommended future testing improvements include API integration tests,
database testing with Testcontainers, AI response evaluation, and
failure-handling tests.

## 10. Security Considerations

Security is an important consideration for an enterprise incident
management platform.

The current MVP should be treated as a development scaffold, not a
production-secured platform.

Important security enhancements include:

-   Authentication and role-based access control.
-   Secure API authorization.
-   Environment-based secret management.
-   Input validation and sanitization.
-   Rate limiting and request monitoring.
-   Protection of sensitive application logs.
-   Audit logging for investigation activities.
-   Secure communication between services.
-   Human approval before remediation.

Never expose sensitive logs, credentials, or API keys in public
repositories.

## 11. Future Enhancements

The following capabilities are planned opportunities for extending
IntelliOps:

-   **Retrieval-Augmented Generation (RAG):** Use historical incident
    information and technical documentation as investigation context.
-   **Vector Database:** Add PostgreSQL with pgvector for semantic
    retrieval.
-   **Multi-Agent Workflows:** Introduce specialized agents for log
    analysis, incident investigation, and resolution planning.
-   **MCP Integration:** Explore Model Context Protocol for standardized
    access to external tools.
-   **Kafka Integration:** Support event-driven incident processing.
-   **Observability:** Add Prometheus and Grafana for application
    monitoring.
-   **Cloud Deployment:** Deploy the platform using AWS or Azure.
-   **Advanced Security:** Introduce authentication, RBAC, audit trails,
    and stronger data protection.
-   **AI Evaluation:** Measure the quality, reliability, and consistency
    of AI-generated recommendations.

## 12. Learning Outcomes

This project explores the integration of enterprise backend development
and modern AI engineering concepts.

Key areas include:

-   Building REST APIs using Java and Spring Boot.
-   Designing backend application components.
-   Integrating LLM capabilities into Java applications.
-   Exploring Agentic AI and tool-calling workflows.
-   Managing relational data using PostgreSQL.
-   Building frontend applications using React.
-   Containerizing applications using Docker.
-   Implementing automated testing and CI workflows.
-   Designing human-in-the-loop AI systems.

## 13. Project Status

**Current Stage:** Initial MVP / Development Scaffold

The repository provides a foundation for incident management, log
processing, AI-assisted investigation, a React dashboard, database
integration, and CI.

Additional implementation, integration testing, security hardening, and
deployment validation are required before production use.

## 14. Contribution

Contributions and suggestions are welcome.

1.  Fork the repository.
2.  Create a feature branch.
3.  Implement your changes.
4.  Add or update relevant tests.
5.  Submit a pull request with a clear explanation.

## 15. License

This project is available for learning, experimentation, and further
development. A formal open-source license should be added to the
repository before reuse or redistribution under specific licensing
terms.

------------------------------------------------------------------------

**Built with Java, Spring Boot, Spring AI, React, and PostgreSQL.**

Exploring the intersection of Enterprise Backend Engineering and Agentic
AI.
