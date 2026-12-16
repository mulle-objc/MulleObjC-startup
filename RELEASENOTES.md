### 0.23.1








* README now shows how to fetch mulle-core, mulle-core-all-load, mulle-objc-runtime, and mulle-objc-debug via CMake FetchContent, each with a configurable ``*_TAG`` cache variable



* Link mulle-sde references to https://mulle-sde.github.io/ instead of the GitHub repo
* Rename the "Legacy Installation" section to "Manual Installation"


* AGENTS.md now provides a situation-to-command table for build, test, and navigation tasks
* added hard rules, "done means verified" guidance, and mulle-objc/style/memory conventions
* removed the obsolete mandatory-first-steps and CMake boilerplate sections

## 0.23.0







* README now shows how to fetch mulle-core, mulle-core-all-load, mulle-objc-runtime, and mulle-objc-debug via CMake FetchContent, each with a configurable ``*_TAG`` cache variable



* Link mulle-sde references to https://mulle-sde.github.io/ instead of the GitHub repo
* Rename the "Legacy Installation" section to "Manual Installation"


* AGENTS.md now provides a situation-to-command table for build, test, and navigation tasks
* added hard rules, "done means verified" guidance, and mulle-objc/style/memory conventions
* removed the obsolete mandatory-first-steps and CMake boilerplate sections


## 0.22.0


feature: report stack traces on Objective-C runtime exceptions at startup

* startup now installs a stacktrace callback so universe failures print backtraces
* new mulle-stacktrace dependency added to clib.json


### 0.21.1

Various small improvements
