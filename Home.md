Welcome to the zeroclaw wiki! 🦀

Please note that ZeroClaw is improving and growing quickly, and we don’t yet have automation to keep this wiki up to date, so some parts may be slightly outdated. Please refer to the source code as the source of truth.

Last updated: Feb 18, 2026

**Table Of Contents**

1. [**Overview**](https://github.com/zeroclaw-labs/zeroclaw/wiki/01-Overview)

2. [**Getting Started**](https://github.com/zeroclaw-labs/zeroclaw/wiki/02-Getting-Started)
   1. [Installation](https://github.com/zeroclaw-labs/zeroclaw/wiki/02.1-Installation)
   2. [Onboarding Wizard](https://github.com/zeroclaw-labs/zeroclaw/wiki/02.2-Onboarding-Wizard)
   3. [First Steps](https://github.com/zeroclaw-labs/zeroclaw/wiki/02.3-First-Steps)

3. [**Core Architecture**](https://github.com/zeroclaw-labs/zeroclaw/wiki/03-Core-Architecture)
   1. [Trait-Driven Design](https://github.com/zeroclaw-labs/zeroclaw/wiki/03.1-Trait-Driven-Design)
   2. [Security Model](https://github.com/zeroclaw-labs/zeroclaw/wiki/03.2-Security-Model)
   3. [Message Processing Flow](https://github.com/zeroclaw-labs/zeroclaw/wiki/03.3-Message-Processing-Flow)

4. [**Configuration**](https://github.com/zeroclaw-labs/zeroclaw/wiki/04-Configuration)
   1. [Configuration File Reference](https://github.com/zeroclaw-labs/zeroclaw/wiki/04.1-Configuration-File-Reference)
   2. [Environment Variables](https://github.com/zeroclaw-labs/zeroclaw/wiki/04.2-Environment-Variables)
   3. [Secret Management](https://github.com/zeroclaw-labs/zeroclaw/wiki/04.3-Secret-Management)
   4. [Workspace Management](https://github.com/zeroclaw-labs/zeroclaw/wiki/04.4-Workspace-Management)

5. [**Providers**](https://github.com/zeroclaw-labs/zeroclaw/wiki/05-Providers)
   1. [Built-in Providers](https://github.com/zeroclaw-labs/zeroclaw/wiki/05.1-Built-In-Providers)
   2. [Custom Providers](https://github.com/zeroclaw-labs/zeroclaw/wiki/05.2-Custom-Providers)
   3. [Provider Resilience](https://github.com/zeroclaw-labs/zeroclaw/wiki/05.3-Provider-Resilience)
   4. [Tool Calling Architecture](https://github.com/zeroclaw-labs/zeroclaw/wiki/05.4-Tool-Calling-Architecture)

6. [**Channels**](https://github.com/zeroclaw-labs/zeroclaw/wiki/06-Channels)
   1. [Channel Architecture](https://github.com/zeroclaw-labs/zeroclaw/wiki/06.1-Channel-Architecture)
   2. [Channel Implementations](https://github.com/zeroclaw-labs/zeroclaw/wiki/06.2-Channel-Implementations)
   3. [Channel Security](https://github.com/zeroclaw-labs/zeroclaw/wiki/06.3-Channel-Security)
   4. [Runtime Model Switching](https://github.com/zeroclaw-labs/zeroclaw/wiki/06.4-Runtime-Model-Switching)

7. [**Agent Core**](https://github.com/zeroclaw-labs/zeroclaw/wiki/07-Agent-Core)
   1. [Agent Turn Cycle](https://github.com/zeroclaw-labs/zeroclaw/wiki/07.1-Agent-Turn-Cycle)
   2. [Tool Execution](https://github.com/zeroclaw-labs/zeroclaw/wiki/07.2-Tool-Execution)
   3. [History Management](https://github.com/zeroclaw-labs/zeroclaw/wiki/07.3-History-Management)
   4. [System Prompt Construction](https://github.com/zeroclaw-labs/zeroclaw/wiki/07.4-System-Prompt-Construction)

8. [**Tools**](https://github.com/zeroclaw-labs/zeroclaw/wiki/08-Tools)
   1. [Core Tools](https://github.com/zeroclaw-labs/zeroclaw/wiki/08.1-Core-Tools)
   2. [Browser and HTTP Tools](https://github.com/zeroclaw-labs/zeroclaw/wiki/08.2-Browser-And-HTTP-Tools)
   3. [Integration Tools](https://github.com/zeroclaw-labs/zeroclaw/wiki/08.3-Integration-Tools)
   4. [Hardware Tools](https://github.com/zeroclaw-labs/zeroclaw/wiki/08.4-Hardware-Tools)

9. [**Memory System**](https://github.com/zeroclaw-labs/zeroclaw/wiki/09-Memory-System)
   1. [Memory Backends](https://github.com/zeroclaw-labs/zeroclaw/wiki/09.1-Memory-Backends)
   2. [Hybrid Search](https://github.com/zeroclaw-labs/zeroclaw/wiki/09.2-Hybrid-Search)
   3. [Memory Snapshot](https://github.com/zeroclaw-labs/zeroclaw/wiki/09.3-Memory-Snapshot)

10. [**Gateway**](https://github.com/zeroclaw-labs/zeroclaw/wiki/10-Gateway)
    1. [Gateway Security](https://github.com/zeroclaw-labs/zeroclaw/wiki/10.1-Gateway-Security)
    2. [Gateway API Reference](https://github.com/zeroclaw-labs/zeroclaw/wiki/10.2-Gateway-API-Reference)

11. [**Scheduler**](https://github.com/zeroclaw-labs/zeroclaw/wiki/11-Scheduler)
    1. [Cron Job Configuration](https://github.com/zeroclaw-labs/zeroclaw/wiki/11.1-Cron-Job-Configuration)
    2. [Scheduler Security](https://github.com/zeroclaw-labs/zeroclaw/wiki/11.2-Scheduler-Security)

12. [**Development Guide**](https://github.com/zeroclaw-labs/zeroclaw/wiki/12-Development-Guide)
    1. [Contributing](https://github.com/zeroclaw-labs/zeroclaw/wiki/12.1-Contributing)
    2. [CI/CD Workflows](https://github.com/zeroclaw-labs/zeroclaw/wiki/12.2-CI-CD-Workflows)
    3. [Testing](https://github.com/zeroclaw-labs/zeroclaw/wiki/12.3-Testing)
    4. [Code Ownership](https://github.com/zeroclaw-labs/zeroclaw/wiki/12.4-Code-Ownership)

13. [**Deployment**](https://github.com/zeroclaw-labs/zeroclaw/wiki/13-Deployment)
    1. [Docker Deployment](https://github.com/zeroclaw-labs/zeroclaw/wiki/13.1-Docker-Deployment)
    2. [Native Binary Deployment](https://github.com/zeroclaw-labs/zeroclaw/wiki/13.2-Native-Binary-Deployment)
    3. [Production Configuration](https://github.com/zeroclaw-labs/zeroclaw/wiki/13.3-Production-Configuration)

14. [**Maturity Framework**](https://github.com/zeroclaw-labs/zeroclaw/wiki/14-Maturity-Framework)
    1. [Intentional Architecture](https://github.com/zeroclaw-labs/zeroclaw/wiki/14.1-Intentional-Architecture)
    2. [Documentation Standards](https://github.com/zeroclaw-labs/zeroclaw/wiki/14.2-Documentation-Standards)
    3. [Project Governance](https://github.com/zeroclaw-labs/zeroclaw/wiki/14.3-Project-Governance)
    4. [Engineering Infrastructure](https://github.com/zeroclaw-labs/zeroclaw/wiki/14.4-Engineering-Infrastructure)
    5. [Contribution Culture](https://github.com/zeroclaw-labs/zeroclaw/wiki/14.5-Contribution-Culture)
