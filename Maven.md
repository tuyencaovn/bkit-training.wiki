# Maven Basics

1. Maven lifecycle
* validate - validate the project is correct and all necessary information is available
* compile - compile the source code of the project
* test - test the compiled source code using a suitable unit testing framework. These tests should not require the code be packaged or deployed
* package - take the compiled code and package it in its distributable format, such as a JAR.
* verify - run any checks on results of integration tests to ensure quality criteria are met
* install - install the package into the local repository, for use as a dependency in other projects locally
* deploy - done in the build environment, copies the final package to the remote repository for sharing with other developers and projects.

2. Project Object Model (POM)

The minimum requirement for a POM are the following:
* project root
* modelVersion - should be set to 4.0.0
* groupId - the id of the project's group.
* artifactId - the id of the artifact (project)
* version - the version of the artifact under the specified group

3. Maven repositories: Central, Local, and Remote.

# Maven Dependencies

1. Declaring and managing dependencies.

2. Dependency scopes: compile, provided, runtime, test, system, and import.

3. Transitive dependencies and conflict resolution.

# Maven Plugins

1. Introduction to Maven plugins and their role.

2. Commonly used plugins: Compiler, Surefire, Failsafe, Javadoc, etc.

3. Custom plugin development.

# Maven Lifecycles, Phases, and Goals

1. Understanding the default, clean, and site lifecycles.

2. Exploring lifecycle phases like compile, test, package, install, deploy.

3. Associating plugins with lifecycle phases.

# Build Profiles

1. Creating and configuring profiles.

2. Activation of profiles based on various conditions.

# Maven Repositories

1. Using and configuring Maven Central, local cache, and custom repositories.

2. Deploying artifacts to repositories.

3. Repository management using Nexus and Artifactory.

# Multi-Module Projects

1. Structuring and building multi-module (or multi-project) Maven setups.

2. Parent POMs and module inheritance.

# Version Management

1. Semantic versioning in Maven.

2. Handling SNAPSHOT versions.

3. Dependency version conflict resolution.

# Maven Archetypes

1. Using archetypes for project scaffolding.

2. Creating custom archetypes.

# Maven Properties and Resource Filtering

1. Using properties in POM files.

2. Resource filtering for environment-specific configurations.