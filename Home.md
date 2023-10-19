# Software Development Notes

### Vocabulary and quotes

Devops - the union of people, process and technology to enable continuous delivery of value to your end users

CICD- continuous automation

“If data is the atom information is matter”

### Coding Paradigms

- I**mperative**: HOW the results are to be obtained
    - Java, C, C++, Python, etc.
- **Declarative:** WHAT the program should accomplish
    - SQL, XSQL, etc.
    - Functional programming (subset): functions, blocks of code, discourage changes in the value of variables through assignment, use of recursion instead. F#, Lisp, Python, Ruby, JavaScript
- **Object Oriented**: “objects”, entities that may contain data in the form of fields/attributes and code in the form of procedures/methods. Often class-based, an object is an instance of a class
    - C, C++, Java, Python
- **Multi Paradigms:** supports more than one paradigm
    - C++, Java, Python (OOP and imperative/procedural programming)

### Historic Disaster example

9-hour breakdown of AT&T's long distance telephone network caused by an untested code patch

### Organisational Charts Aligned to Software Development Process

![Screenshot 2023-08-31 at 17.59.35.png](Software%20Development%20Notes%2039d4acf9bd324923b75e85ba8c1f68fa/Screenshot_2023-08-31_at_17.59.35.png)

### Devops Requires a New Structure

![Screenshot 2023-08-31 at 18.16.56.png](Software%20Development%20Notes%2039d4acf9bd324923b75e85ba8c1f68fa/Screenshot_2023-08-31_at_18.16.56.png)

## Software Processes

Linear model

![Screenshot 2023-08-31 at 19.02.40.png](Software%20Development%20Notes%2039d4acf9bd324923b75e85ba8c1f68fa/Screenshot_2023-08-31_at_19.02.40.png)

Iterative model

![Screenshot 2023-08-31 at 19.02.56.png](Software%20Development%20Notes%2039d4acf9bd324923b75e85ba8c1f68fa/Screenshot_2023-08-31_at_19.02.56.png)

Agile model

![Screenshot 2023-08-31 at 19.03.07.png](Software%20Development%20Notes%2039d4acf9bd324923b75e85ba8c1f68fa/Screenshot_2023-08-31_at_19.03.07.png)

# Software Development Lifecycle (SDLC)

Planning → ADDTDM

![Screenshot 2023-08-31 at 17.35.44.png](Software%20Development%20Notes%2039d4acf9bd324923b75e85ba8c1f68fa/Screenshot_2023-08-31_at_17.35.44.png)

## Planning & Design Phase

Project Plan Example - Linear

![Screenshot 2023-08-31 at 19.10.36.png](Software%20Development%20Notes%2039d4acf9bd324923b75e85ba8c1f68fa/Screenshot_2023-08-31_at_19.10.36.png)

### Software Requirement Specification (SRS/SDD) Documents

- Database diagrams
    
    ![Screenshot 2023-10-18 at 13.57.19.png](Software%20Development%20Notes%2039d4acf9bd324923b75e85ba8c1f68fa/Screenshot_2023-10-18_at_13.57.19.png)
    
- CAD Drawings - hardware
- Design Sketches - system architecture and GUI Mockup
- System Sketches, Flow charts etc.
    
    ![Screenshot 2023-10-18 at 13.56.58.png](Software%20Development%20Notes%2039d4acf9bd324923b75e85ba8c1f68fa/Screenshot_2023-10-18_at_13.56.58.png)
    
- Written High-Level requirements
    
    ![Screenshot 2023-10-18 at 13.57.32.png](Software%20Development%20Notes%2039d4acf9bd324923b75e85ba8c1f68fa/Screenshot_2023-10-18_at_13.57.32.png)
    
- UML Diagrams
    
    ![Screenshot 2023-10-18 at 13.56.18.png](Software%20Development%20Notes%2039d4acf9bd324923b75e85ba8c1f68fa/Screenshot_2023-10-18_at_13.56.18.png)
    

### Requirements Engineering

- User vs System
- Functional vs Non-functional(system constraints)

“Without collaboration, analyst approves the requirement, only for the designer to deem it unfeasible later in the process”

Elicitation

Analysis

Specification

Validation

Management

**Requirement**

- Completeness: all possible constraints and complete range of I/O
- Consistency: Identification id to track possible conflicts
- Implementation: what not how
- Unambiguous: unique, ambiguous requirements  can be implemented in various valid ways
- Traceable: unique id, maintenance and change management
- Quantitative: Customers usually give vague non-functional requirements
- Achievable: designers often help in identifying technical feasibility
- Testable: collaboration analysis and testing teams

### **Software Modelling**

Describes the system from different abstraction levels

**Specification**

production, review, evaluation of SRS document

**Validation**

finding potential problems to reduce cost of later discovery

**Management**

controls changes, version control, status tracking, planning further aspects or RE

### Analysis modelling

How actors interact with the system, under which constraints etc.

Input to derive Acceptance Tests

### Models

**Structured Analysis**

process and procedures

Data flow diagrams, psuedo code, data dictionary, entity relationships diagram

SDLC method

well defined projects with stable requirements

high risk low reusability

old and not preferred

**Object-Oriented Analysis & Design (OOAD)**

data structure and real-word objects

incremental or iterative method

large projects with changing requirements

low risk high reusability

new and mostly preferred

different perspectives

**Unified Modelling Language(UML)**

**4+1 View model:** logical, development, process and physical view. utalizes UML

![Screenshot 2023-10-18 at 21.38.51.png](Software%20Development%20Notes%2039d4acf9bd324923b75e85ba8c1f68fa/Screenshot_2023-10-18_at_21.38.51.png)

**Modelling notations are:**

**Static:** parts that make up system and their relationships

- Use cases (scenarios view)
- Class diagram (logical view)

**Dynamic :** interaction between parts 

- State transition diagram and control flow diagram (logical view)

### **Software design principles:**

- Decomposition and modularization
- Encapsulation and information hiding
- Seperation of interface and implementation
- Sufficiency, completeness, and primitiveness
- Coupling and Cohesion
- Separation of concerns

### **Software Key issues:**

- concurrency
- control and handling of events
- Data persistence
- Distribution of Components (across computer and network hardware)
- Error and Exception Handling and Fault Tolerance
- Interaction and Presentation
- Security

### SDLC - Design

- Document the Software Requirements Specifications (SRS) for the app on GitHub wiki, including (but not limited to) the following sections:
    
    1. Introduction
    
    2. Constrains
    
    3. General System Description
    
    a) System
    
    b) System Architecture design
    
    c) Release strategy & environments design
    
    4. Functional requirements
    
    5. Interface requirements
    
    6. Non-functional requirements
    
    a. System maintenance and support
    
    7. Software modelling
    
    a) Use Case and Sequential model
    
    b) Class model
    
    c) Database modelling
    
    8. Software Quality Assurance (SQA) requirements
    
    a) Test plan
    

## Development Phase

The whole development team should develop in a single shared branch and not commit to release branches

### Version control system

**Local**

limited to local user no collaboration, simple database of change history

**Central**

central server which hosts the files, enables teamwork, visibility administration have fine-grain control

**Distributed**

Clients fully mirror the repository locally, keep working without server connectivity, manage local repository freely

### Working with git

configure git

remote - common repository that all team members use to push and fetch change

clone - built into git

fork - a copy of a repository, not bult into git but a git workflow

Git keeps snapshots of entire state of project everytime you commit

### Branching

isolating changes and later merging them - parallell development

b1 branch will not see changes on main branch

clone to your local machine and then branch

pull commits from server to your local main and then merge branch to your local main

push your local main to synchronise with server

### Branching Strategies

- Master only (trunk-based): short lived feature bracnches and deployment cycles to prod, feature branch, code review process, automated builds and validation
- Git flow: master always reflection of live code, multiple long live branches, large teams building downloadable software, overly complex for smaller teams
- Github flow: master only long living branch, master always stable and ready for release, continuous delivery, pull requests to test environment before merged into master
- Microsoft Release Branch Flow: cherry pick changes from master into release branch
- Feature branching: for feature isolation, multiple developers acan work together on same feature, used with other branching strategies, reverse integrate back to master when criteria agreed to be met
- Development isolation
- Feature isolation (topic based)
- Release isolation
- Servicing isolation
- Hotfix isolation

### Tools

- Keep branching strategies as simple as possible
- Master is always ready for production
- Merge to master as fast as possible
- Branch only if necessary
- Keep feature branches as short lived as possible

**Flask**

Micro framework for python which makes programming a website much easier than using plain HTTPServer

**Jinja**

Templating language

**Flask SQL Alchemy**

Flask extension to manage databases in code (code-first)

**Vue.js**

Progressive frontend JavaScript lightweight framework, Single Page Application, Virtual DOM(only updates the pieces of the page thatneed to be updated)

### Azure

App service plan is the environment where our app is running

Azure database for postgresSQL - flexible server

Azure natively understands Json (ARM template) and Bicep (a domain-specific declarative language for Azure IaC) that is translated to json

### Bicep

Implicit vs Explicit dependencies

`param` lets you set values from outside the template, can use a parameter file

@sys.description(`…`)Decorators can be used for constraints or metadata, mark as secure, specify allowed values, set max/min length, set max/min value and provide a description

Deploy with conditions and loops to deploy multiple resources

Bicep Modules: individual Bicep files which you van reference, reusable templates

Configuration within azure: 

startup command - how it should start running when run

## Testing Phase

### **Software Quality Assurance (SQA)**

Meet requirements, customer needs and reliability and maintainability

### Testing

Often runs parallell to the development phase since many teams immediately test the code they write. Test Driven Development(TDD): automated unit tests prior to implementation of code

White, Black, Grey Box.

**Unit Testing**

after completion each unit is tested by developer

**Integration Testing**

errors may rise in the build when indepndently developed components integrate

**System Testing**

whole softare from each perspective

**Acceptance Testing**

business requirements, acceptable for delivery

### **Pytest**

**Unit test example:** can account be created successfully

**Functional test example:** Does the route used to create new accounts work properly?

Fixture initialize tests to a known state, Multiple fixtures can be run

![Screenshot 2023-10-18 at 23.24.34.png](Software%20Development%20Notes%2039d4acf9bd324923b75e85ba8c1f68fa/Screenshot_2023-10-18_at_23.24.34.png)

![Screenshot 2023-10-18 at 23.24.47.png](Software%20Development%20Notes%2039d4acf9bd324923b75e85ba8c1f68fa/Screenshot_2023-10-18_at_23.24.47.png)

The scope defines WHEN a fixture will be run

- function – run once per test function (default)
- class – run once per test class
- module – run once per module (i.e. test file)
- session – run once per session (i.e. per call to pytest)

## Deployment Phase

![Screenshot 2023-10-18 at 14.06.53.png](Software%20Development%20Notes%2039d4acf9bd324923b75e85ba8c1f68fa/Screenshot_2023-10-18_at_14.06.53.png)

### Workloads

discrete collection of components and data you manage with several instances(environments) so you can experiment, develop, and test changes to the workload before deploy to the production instances

### **GitHub Actions**

- **Events** trigger workflows, e.g. a push to a branch
- **Workflows** contain one or more jobs, which contains one or more steps
- These steps can reference **actions** or execute commands

workflows stored as yml files, live logs and visualized workflow execution, built in secret store, GitHub- or self-hosted runners, community-powered

![Screenshot 2023-10-18 at 23.54.40.png](Software%20Development%20Notes%2039d4acf9bd324923b75e85ba8c1f68fa/Screenshot_2023-10-18_at_23.54.40.png)

Preconfigured workflows on github marketplace: GitHub analyzes your code andsuggests the workflows based onyour language and framework

We have defined a new environment where our application will run Github CI (“ghci”), so we need toaccount for that in our configuration management code

Notice how we are authenticatingagainst Azure with a publish profile.This is to specific, the best way isto use a Service Principal.

All secrets can be accessed using the same syntax;${{ secrets.<SECRET_NAME> }}

every workflow run provisions a GITHUB_TOKEN secret by default:

- permissions syntax for granular permissions on workflow- or job-level○, Can’t trigger other workflows

### On Premises vs Cloud Infrastructure

- Costs and maintenance
- Security
- Compliance
- Scalability: up, down, out, in, auto scale
- Data Backup

![Screenshot 2023-10-19 at 00.15.07.png](Software%20Development%20Notes%2039d4acf9bd324923b75e85ba8c1f68fa/Screenshot_2023-10-19_at_00.15.07.png)

### Azure Resource Manager

deployment and management service for Azure. It provides a management layer that enables you to create, update, and delete resources, requires json template

![Screenshot 2023-10-19 at 00.23.01.png](Software%20Development%20Notes%2039d4acf9bd324923b75e85ba8c1f68fa/Screenshot_2023-10-19_at_00.23.01.png)

- Management groups
- Subscriptions
- Resource Groups

### Azure App Service

Azure App Service is an HTTP-based service for hosting webapplications, REST APIs, and mobile back ends, pay for compute resources ypu use

### Azure Database for PostgreSQL

Flexible Server is a fully managed database service, stop/start, burstable compute tier, 

## Maintenance Phase

fix bugs, resolve customer issues, manage software changes

Incident Response Overview

![Screenshot 2023-08-31 at 19.34.12.png](Software%20Development%20Notes%2039d4acf9bd324923b75e85ba8c1f68fa/Screenshot_2023-08-31_at_19.34.12.png)

### **SDLC Methodologies**

**Waterfall**

**V-shaped**

![Screenshot 2023-08-31 at 19.42.28.png](Software%20Development%20Notes%2039d4acf9bd324923b75e85ba8c1f68fa/Screenshot_2023-08-31_at_19.42.28.png)

- + clarity with no overlapping stages, easy to manage, adaptability to changing team
- - cost at each stage
- - no changes at testig stage
- - not suitable for complex projects
- - documentation at every stage takes time
- - only ready while processess are over

![Screenshot 2023-08-31 at 19.42.14.png](Software%20Development%20Notes%2039d4acf9bd324923b75e85ba8c1f68fa/Screenshot_2023-08-31_at_19.42.14.png)

- + early error detection, close development and testing team, easy to manage, strict flow
- - can’t adapt new requirements during project
- - not for long-term projects
- - focus on business requirements, software complexity overlooked
- - working system late into project

**Rapid-Application Development/Prototyping**

![Screenshot 2023-10-18 at 14.17.01.png](Software%20Development%20Notes%2039d4acf9bd324923b75e85ba8c1f68fa/Screenshot_2023-10-18_at_14.17.01.png)

- + easy feedback with prototypes, user involvement, errors fixed early
- time consuming, effort in prototype instead of system, users confuse between prototypa and final product, no effort in complying with coding standards, error management etc,

**Spiral**

![Screenshot 2023-10-18 at 14.17.12.png](Software%20Development%20Notes%2039d4acf9bd324923b75e85ba8c1f68fa/Screenshot_2023-10-18_at_14.17.12.png)

sequential approach while working like a prototype

- + large projects, focused on risk analysis, software available at early stage, customer feedback early
- - expertise in risk analysis and mitigation, unsuitable for smaller projects, might be costly due to expertise and continous cycle

### Minimal Viable Product

Give end users an MVP to increase customer satisfaction

![Screenshot 2023-08-31 at 18.13.08.png](Software%20Development%20Notes%2039d4acf9bd324923b75e85ba8c1f68fa/Screenshot_2023-08-31_at_18.13.08.png)

**Incremental**

**Iterative**

**Agile**

![Screenshot 2023-10-18 at 14.30.26.png](Software%20Development%20Notes%2039d4acf9bd324923b75e85ba8c1f68fa/Screenshot_2023-10-18_at_14.30.26.png)

- + early software, changing requirements, customer feedback, early issue detection
- - lacking documentation, overlapping phases, difficult to estimate cost, not enough time for design phase, cycles may distract from overall goal

**Rational Unified Model**

![Screenshot 2023-10-18 at 14.33.43.png](Software%20Development%20Notes%2039d4acf9bd324923b75e85ba8c1f68fa/Screenshot_2023-10-18_at_14.33.43.png)

- + focus on software product not on documentation, adress high risks early, continuous refining of requirements
- - not clear implementation guide, free tailoring, not agile but could be with right artifacts
