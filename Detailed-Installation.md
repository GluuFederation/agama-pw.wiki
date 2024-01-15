# Overview

This project is a sample of password-based authentication. Authentication flow designed and developed using Agama and Agama Lab. If you are interested in low-code development and eager to create your authentication flow with drag-and-drop features, then Agama Lab is the right choice for you.

What is Agama? To gain a better understanding, please visit [here](https://docs.jans.io/head/agama/introduction). 

The **"agama-pw"** project can be constructed using Agama Lab. To learn more about Agama Lab, please visit [here](https://gluu.org/agama-lab).

# Pre-requisite
Let's take a look at what you need:
1. An account in [Agama Lab](https://gluu.org/agama-lab/).
2. Basic knowledge about [Agama](https://docs.jans.io/head/agama/introduction).
3. Commonly used [Bean](https://docs.jans.io/head/admin/developer/managed-beans/#1-authenticationservice) for your authentication flow.
4. [Jans server](https://docs.jans.io/head/admin/install/).

To quickly adapt to Agama projects like **"agama-pw"** please visit [Quick Start Using Agama Lab](https://docs.jans.io/head/admin/developer/agama/quick-start-using-agama-lab/).

Once flow is completed, you will need to establish a connection between your flow and an engine like Jans Server. To learn more about Engine and Bridge Configuration, please visit [here](https://docs.jans.io/head/admin/developer/agama/engine-bridge-config/).

# Deploy and Test

## Deployment 

* Download the release package from the Github [releases](https://github.com/GluuFederation/agama-pw/releases)
  ```
  wget https://github.com/GluuFederation/agama-pw/releases/download/v1.0.1/agama-pw.gama
  ```
* Verify integrity of the downloaded package by verifying published `sha256sum`.
  Download `sha256sum` file for the package
  ```
  wget https://github.com/GluuFederation/agama-pw/releases/download/v1.0.1/agama-pw.gama.sha256sum
  ```
  Check the hash if it is matching
  ```
  sha256sum -c agama-pw.gama.sha256sum
  ```
  output similar to below should confirm the integrity of the downloaded package.
  ```
  agama-pw.gama: OK
  ```

* Follow this [guideline](https://docs.jans.io/head/admin/developer/agama/quick-start-using-agama-lab/#deploy-agama-project) to deploy an Agama Project.

## Test Deployment

You'll need an OpenID Connect test RP. You can try [oidcdebugger](https://oidcdebugger.com/),
[jans-tarp](https://github.com/JanssenProject/jans/tree/main/demos/jans-tarp) or [jans-tent](https://github.com/JanssenProject/jans/tree/main/demos/jans-tent). Check out this video to see
an example of **agama-pw** in action:

<!-- https://github.com/GluuFederation/agama-pw/assets/43112579/e595b9a4-01b7-441f-a13f-c91f3dcbad97 -->

https://www.loom.com/share/73edb35bdfbf4497b1ffab17d9a66ad1?sid=354c60b7-7aeb-45dc-b828-b2668f46a6df
