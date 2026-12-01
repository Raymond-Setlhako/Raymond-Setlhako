{align="center"}
```{=html}
<!-- Blue animated introduction -->
```
`<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=24&duration=3000&pause=900&color=3B82F6&center=true&vCenter=true&width=720&lines=Hi%2C+I'm+Thabang+Setlhako;Java+Backend+Developer+in+Progress;Building+REST+APIs+with+Spring+Boot;Learning.+Building.+Testing.+Improving." alt="Animated introduction" />`{=html}

```{=html}
<h3>
```
Software Engineering Student · Backend API Development
```{=html}
</h3>
```
```{=html}
<p>
```
`<img src="https://img.shields.io/badge/FOCUS-Backend%20Development-1D4ED8?style=for-the-badge" alt="Focus: Backend Development" />`{=html}
`<img src="https://img.shields.io/badge/PRIMARY%20LANGUAGE-Java-2563EB?style=for-the-badge&logo=openjdk&logoColor=white" alt="Primary language: Java" />`{=html}
`<img src="https://img.shields.io/badge/LOCATION-South%20Africa-1E40AF?style=for-the-badge" alt="Location: South Africa" />`{=html}
```{=html}
</p>
```
```{=html}
<p>
```
`<a href="https://github.com/Raymond-Setlhako">`{=html}
`<img src="https://img.shields.io/badge/GitHub-Raymond--Setlhako-0F172A?style=flat&logo=github&logoColor=white" alt="GitHub profile" />`{=html}
`</a>`{=html}
```{=html}
</p>
```
👨🏽‍💻 About Me
I'm Thabang Setlhako, a BSc Information Technology (Software
Engineering) student at Eduvos, based in South Africa.

I'm primarily focused on backend development and API engineering. I
enjoy understanding how applications work behind the scenes --- how
clients communicate with servers, how APIs process requests, and how
databases store and retrieve information.

At the moment, I'm developing my skills through practical Java and
Spring Boot projects, learning to design RESTful endpoints, work with
PostgreSQL, test APIs, and structure backend applications.
- 🔭 Current focus: Java, Spring Boot and REST API development
- 🗄️ Databases: PostgreSQL and SQL
- 🧪 API testing: Postman
- 🌱 Currently improving: Backend architecture, validation, error
  handling and clean code
- 🎯 Career direction: Java Backend Developer / Software Engineer
My approach: Learn the concept → build it → test it → understand
what happens behind the scenes → improve it.

🧰 Tech Stack
::: {align="center"}
### Languages

`<img src="https://skillicons.dev/icons?i=java,sql&theme=light" alt="Java and SQL" />`{=html}

### Backend & Database

`<img src="https://skillicons.dev/icons?i=spring,postgres&theme=light" alt="Spring Boot and PostgreSQL" />`{=html}

### Tools

`<img src="https://skillicons.dev/icons?i=git,github,postman,idea,vscode,netbeans&theme=light" alt="Git, GitHub, Postman, IntelliJ IDEA, VS Code and NetBeans" />`{=html}
:::🚀 Featured Projects
1. Java Backend Development --- REST API
My main backend development project.

A hands-on project focused on building a REST API with Java and Spring
Boot, connecting application logic to a PostgreSQL database, and testing
API behaviour with Postman.

What I'm practising: - Designing REST endpoints - Working with HTTP
methods and status codes - Structuring a Spring Boot application -
Separating controller, service and data-access responsibilities -
Connecting to PostgreSQL - Validating incoming request data - Testing
requests and responses with Postman

2. Java SE Learning
A collection of Java exercises and mini-projects documenting my progress
with the Java language and programming fundamentals.

Topics covered include: - Variables, data types and user input -
Operators and conditional statements - Loops, methods and arrays -
Strings and object-oriented programming - Problem-solving through
practical exercises

⚙️ Backend Simulations & Architecture
The diagrams below illustrate the backend concepts I'm learning and
implementing. They are conceptual simulations of the request flow and
application structure, rather than live-running services.
1. API Request & Response Lifecycle
A client sends an HTTP request to an endpoint. The backend processes it
and returns an HTTP response.
```mermaid
sequenceDiagram
    autonumber
    actor Client
    participant API as Spring Boot API
    participant Controller
    participant Service
    participant Repository
    participant DB as PostgreSQL

    Client->>API: HTTP request (GET /students)
    API->>Controller: Route request
    Controller->>Service: Call business logic
    Service->>Repository: Request student data
    Repository->>DB: Execute database query
    DB-->>Repository: Return records
    Repository-->>Service: Return data
    Service-->>Controller: Return result
    Controller-->>Client: HTTP 200 OK + JSON
```
2. Spring Boot Application Architecture
A layered structure helps keep responsibilities separate and makes an
application easier to maintain.
```mermaid
flowchart TD
    A["Client / Frontend"] -->|"HTTP + JSON"| B["REST Controller"]
    B --> C["Service Layer"]
    C --> D["Repository Layer"]
    D -->|"JPA / SQL"| E[("PostgreSQL Database")]

    B -.-> F["Request validation"]
    C -.-> G["Business rules"]
    D -.-> H["Data access"]

    classDef client fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A,stroke-width:2px
    classDef app fill:#BFDBFE,stroke:#1D4ED8,color:#172554,stroke-width:2px
    classDef data fill:#1E40AF,stroke:#60A5FA,color:#FFFFFF,stroke-width:2px
    class A client
    class B,C,D app
    class E data
```
3. Database CRUD Operations
CRUD represents the four basic operations used to work with application
data.
```mermaid
flowchart LR
    A["API Request"] --> B{"Operation"}
    B -->|"POST"| C["CREATE"]
    B -->|"GET"| D["READ"]
    B -->|"PUT / PATCH"| E["UPDATE"]
    B -->|"DELETE"| F["DELETE"]

    C --> G[("PostgreSQL")]
    D --> G
    E --> G
    F --> G

    G --> H["API Response"]

    classDef request fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A,stroke-width:2px
    classDef operation fill:#BFDBFE,stroke:#1D4ED8,color:#172554,stroke-width:2px
    classDef database fill:#1E40AF,stroke:#60A5FA,color:#FFFFFF,stroke-width:2px
    class A,H request
    class C,D,E,F operation
    class G database
```
  HTTP method       CRUD action   Typical purpose
  POST            Create        Add a new resource
GET             Read          Retrieve resource data
PUT / PATCH   Update        Modify an existing resource
DELETE          Delete        Remove a resource
📊 GitHub Statistics
::: {align="center"}
`<img height="165" src="https://github-readme-stats.vercel.app/api?username=Raymond-Setlhako&show_icons=true&hide_border=true&bg_color=0D1117&title_color=60A5FA&icon_color=3B82F6&text_color=C9D1D9&ring_color=3B82F6" alt="GitHub statistics" />`{=html}

`<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Raymond-Setlhako&layout=compact&hide_border=true&bg_color=0D1117&title_color=60A5FA&text_color=C9D1D9" alt="Most used programming languages" />`{=html}

`<img width="95%" src="https://streak-stats.demolab.com?user=Raymond-Setlhako&hide_border=true&background=0D1117&ring=3B82F6&fire=60A5FA&currStreakLabel=60A5FA&sideLabels=C9D1D9&dates=8B949E&currStreakNum=FFFFFF&sideNums=FFFFFF" alt="GitHub contribution streak" />`{=html}
:::🐍 Contribution Activity
I use GitHub to document my learning, track project progress and share
what I build.
::: {align="center"}
`<img src="https://raw.githubusercontent.com/Platane/snk/output/github-contribution-grid-snake.svg" alt="Animated snake moving through the GitHub contribution graph" />`{=html}
:::Setup note: The contribution snake animation requires a GitHub
Actions workflow in this profile repository. Until that workflow has
generated the output branch and SVG, this image may not display. See
the setup instructions below.

🗺️ My Backend Development Roadmap
```mermaid
flowchart TD
    A["Java Fundamentals"] --> B["Object-Oriented Programming"]
    B --> C["SQL & PostgreSQL"]
    C --> D["Spring Boot"]
    D --> E["REST API Development"]
    E --> F["Validation & Exception Handling"]
    F --> G["Authentication & Security"]
    G --> H["Testing & Documentation"]
    H --> I["Deployment & Cloud"]
    I --> J["Production-ready Backend Projects"]

    classDef done fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A,stroke-width:2px
    classDef current fill:#1D4ED8,stroke:#60A5FA,color:#FFFFFF,stroke-width:2px
    classDef next fill:#EFF6FF,stroke:#93C5FD,color:#1E40AF,stroke-width:1px

    class A,B,C done
    class D,E,F current
    class G,H,I,J next
```
This roadmap represents my learning direction, not a claim that every
topic has already been completed.
🤝 Let's Connect
I'm interested in connecting with other developers, learning from the
software engineering community, and collaborating on projects that help
me grow as a backend developer.
::: {align="center"}
`<a href="https://github.com/Raymond-Setlhako">`{=html}
`<img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />`{=html}
`</a>`{=html}
:::::: {align="center"}
`<img src="https://img.shields.io/badge/BUILT%20WITH-Java%20%7C%20Spring%20Boot%20%7C%20PostgreSQL-2563EB?style=flat-square" alt="Built with Java, Spring Boot and PostgreSQL" />`{=html}

`<br />`{=html}

**Thanks for visiting my profile!**

*Learn · Build · Test · Debug · Improve.*
:::
