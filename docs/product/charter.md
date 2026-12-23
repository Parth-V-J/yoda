# COMANDER — Product Charter

**Product:** COMANDER  
**Repository:** comander  
**Project type:** Open-source desktop engineering workspace  
**Development approach:** Local-first, modular monolith  
**Initial release target:** v0.1.0

## 1. Product vision

COMANDER aims to become a unified engineering operations workspace that connects, observes and coordinates the applications, tools, AI agents and workflows involved in software and engineering work.

It is designed to give individuals and engineering teams a unified understanding of their work environment without requiring them to abandon the specialised applications they already use.

## 2. The problem

Modern engineering work involves multiple independent applications and systems:

- IDEs and code editors.
- Terminals and command-line tools.
- Git and version control systems.
- Compilers, build systems and testing frameworks.
- Containers and development environments.
- AI assistants and autonomous agents.
- Documentation and project management tools.

These tools operate independently. Their information, activity, execution history and resource consumption are often fragmented.

This makes it difficult to understand the overall state of an engineering project or manage multiple automated tools effectively.

## 3. The proposed solution

COMANDER will provide a unified environment for:

- Registering and organising engineering projects.
- Connecting existing development applications and services.
- Collecting and correlating activity from connected tools.
- Monitoring system and project resource consumption.
- Building and observing visual automation workflows.
- Managing AI agents and delegated tasks.
- Tracking execution, usage, failures and operational outcomes.
- Maintaining project knowledge and learning resources.
- Controlling permissions and requiring approval for sensitive operations.

COMANDER is intended to complement existing engineering tools, not replace them.

## 4. Target users

**Individual developers:** People working with multiple development tools, repositories and environments.

**Students and learners:** People who need an organised environment for projects, documentation, experimentation and learning.

**Engineering teams and managers:** People who need visibility into automated workflows, connected tools, AI agents and engineering operations.
## 5. Core product principles

1. Local-first: Core functionality should work on the user's own machine.
2. Resource-efficient: The application must avoid unnecessary background activity and resource consumption.
3. Integration-first: Prefer connecting existing tools over recreating their functionality.
4. Modular: Features should have clear responsibilities and boundaries.
5. Observable: Important operations should produce inspectable activity and execution records.
6. Human-controlled: Sensitive operations require explicit permission or approval.
7. Extensible: New integrations should be possible without rewriting the core application.
8. Transparent: Users should be able to inspect what the application and its integrations are doing.

## 6. What COMANDER is not

- It is not another code editor or IDE.
- It is not intended to replace specialised development applications.
- It is not exclusively an AI coding assistant.
- It is not a system that silently controls a user's machine.
- It is not dependent on an AI model for its fundamental functionality.

## 7. Initial release — v0.1.0

The first usable prototype will establish the core foundation:

- Local engineering project registration.
- Local SQLite persistence.
- Git repository information.
- Basic system resource monitoring.
- Collection of selected engineering activity.
- Import of test results.
- A unified project and activity dashboard.
- Basic integration health reporting.

The initial development milestone may use a command-line interface to validate core functionality before the desktop interface is developed.

## 8. Explicitly excluded from v0.1.0

- Full visual workflow editor.
- Multi-agent orchestration.
- Universal IDE integrations.
- Comprehensive AI token and cost analytics.
- Cloud synchronisation.
- Native mobile applications.
- Unrestricted automated command execution.

These capabilities belong to later milestones.

## 9. Long-term direction

COMANDER should eventually provide a visual and manageable environment in which people can coordinate connected tools, workflows and AI agents.

Its long-term purpose is to make increasingly complex engineering operations understandable, observable and manageable without hiding the underlying technical details from advanced users.

## 10. Success criteria

The project is successful when it provides demonstrable, reliable value to its users.

The first milestone is successful when a user can register an engineering project, persist its information, retrieve meaningful data from connected tools and inspect that information through COMANDER.

The project should remain open source, documented, tested and suitable for continued community development.
