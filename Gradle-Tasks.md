## Dokka and KDoc

Kotlin's documentation generation tool is called Dokka. Dokka has a plugin for Gradle that allows the integrated documentation generations go into the build process.

The language used to document Kotlin code (the equivalent of Java's JavaDoc) is called KDoc.

Dokka and KDoc were used to create a documentation website of the Youtuber-app's code 

## Gradle and Code Coverage (Jacoco)

To generate a website of the code coverage report in the build folder, the jacoco plugin (a new capability) was added to the build.gradle.kts file in the youtuber-app

## Running the Jar

A jar file was generated in the libs folder in the build folder of the app by running the Gradle build jar task. To successfully run the apps generated jar file in the terminal, the tasks.jar code was updated in the build.gradle.kts file. This updated code contained all the dependencies needed it in (this is often called a "fat" jar)  

## Linting

Linting is the automated checking of source code for programmatic and stylistic errors. This is done by using a lint tool (also called a linter). A lint tool is a basic static code analyser. [Source of Definition](https://www.perforce.com/blog/qac/what-lint-code-and-why-linting-important).

[ktlint](https://ktlint.github.io/) was used for linting the Youtuber-app code to check for the programmatic and stylistic errors that occurred throughout the app

