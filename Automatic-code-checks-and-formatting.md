We use a few tools in our build system to check code quality and formatting. The configuration files for these tools are stored in module `build-tools` (https://github.com/jolie/jolie/tree/master/build-tools).

# Code style

The formatter plugin for Maven (https://github.com/revelc/formatter-maven-plugin) automatically formats source code according to the code style used in the project.

The CI system checks that all pull requests respect the code style.

You can see the definition of the Jolie code style here: https://github.com/jolie/jolie/blob/master/build-tools/src/main/resources/java-jolie-style.xml

# PMD

We use [PMD](https://pmd.github.io/) with this ruleset: https://github.com/jolie/jolie/blob/master/build-tools/src/main/resources/pmd-ruleset.xml

We have not activated all the rules that we would like to yet, since that requires a few refactorings. Contributions to respect additional rules are very welcome. Since some rules might be controversial, it is a good idea to discuss whether the rule is desirable first (for example, by opening an issue).