## MAIN GOAL:
* Smooth educational experience for students: they can focus on course content without distraction. 
* Especially: beginners can focus on the basics of programming without having to spend time or get stressed out about other things like IDE configuration at this early stage of their studies, or how to select and send files for auto-grading, etc. 

## BACKGROUND / TERMINOLOGY:
* In Eclipse, we've had one O1 **workspace** containing many **projects** (i.e., programs). Students gradually add more projects to the workspace as the course progresses.
    * In Eclipse, students currently import the projects manually; the required config (e.g., dependencies to other modules) comes packaged as XML with the project files.
* In IntelliJ, we'll have one O1 **project** containing many **modules** (i.e., programs). Students will gradually add more modules to the O1 project as the course progresses.
    * Modules can be added manually in IntelliJ but importing a module and its dependencies has several steps and is error prone. It should not be done manually (by beginners especially). 

## GENERAL ISSUES:
* [The plugin must work reliably on all three major platforms: Linux, Windows, MacOS.](https://github.com/Aalto-LeTech/intellij-plugin/milestone/1)
    * However, we may assume reasonably up-to-date OS versions; there is no need to support old legacy systems.
    * A small but trustworthy feature set is far preferred to a large but untrustworthy set.
* The plugin should eventually be able to support multiple courses but as a first step, it's important and enough to support O1 (while keeping open for extension).
* It's enough to support a single language, English. 

### MUST-HAVE FEATURES:
* [Plugin easy to download and install into a (separately installed) IntelliJ.](https://github.com/Aalto-LeTech/intellij-plugin/milestone/2)
* [Automatically set up the O1 project upon installation:](https://github.com/Aalto-LeTech/intellij-plugin/milestone/4)
    * the O1Library module (with generic tools required by other modules) should always be installed
    * project config should contain info such as year and a list of downloadable modules (URLs)
* [Student can fetch a predefined O1 module to add it to the O1 project](https://github.com/Aalto-LeTech/intellij-plugin/milestone/5)
    * the module (as a zip file?) is downloaded from a URL in A+; cf. the current Eclipse files such as https://grader.cs.hut.fi/static/O1_2019/projects/given/GoodStuff/GoodStuff.zip
    * additional module config is required and should be automatic: Scala SDK dependency, dependency from the module to O1Library (and probably also: dependency from the O1 project to the new submodule), possibly other things as well
* [Can launch the Scala REPL so that the classpath contains a specific module within the O1 project (but not the others) and that module's dependencies](https://github.com/Aalto-LeTech/intellij-plugin/milestone/7). Three possible UIs:	
    1. The plugin always prompts the student to select the module where the REPL runs. (This is what the Scala IDE plugin for Eclipse does but IntelliJ's Scala plugin does not.)
    1. The plugin runs the REPL in whichever module is currently open for editing or otherwise selected within IntelliJ.
    1. A combination of i and ii. 

### VERY IMPORTANT FEATURES
* [Auto-import of O1's IntelliJ preferences file upon plugin installation.](https://github.com/Aalto-LeTech/intellij-plugin/milestone/8)
    * Students could be asked to import this manually, as we do now in Eclipse, but it would be much better if this was automatic. Especially in IntelliJ whose default settings aren't very suitable for O1 (but are fortunately very customizable).
    * Perhaps: allow student opt out?
* [Student can download updated version of module (e.g., if course staff fixes something).](https://github.com/Aalto-LeTech/intellij-plugin/milestone/9)
    * Ideally, this would work for all unchanged files within the student's copy
    * Ideally, student would be pushed a notification when an update is available.
* Auto-update the plugin itself (or notify of available update).
* The plugin checks that its own version is compatible with the O1 project that is open in IntelliJ (and warns if not?)

### DESIRABLE FEATURES
* [REPL further improvements](https://github.com/Aalto-LeTech/intellij-plugin/milestone/15)
    * Display a course-specific message at the top of the REPL when the REPL launches.
    * Auto-import in the REPL: run import o1._ and optional module-specific import commands upon REPL launch.
        * This should be easy to implement with one of Scala REPL's command-line args.
    * "Scala REPL" can be also started from folder.
* [Submissions from the IDE](https://github.com/Aalto-LeTech/intellij-plugin/milestone/13)
    * Student can login in A+ and submit their assignments and see the feedback via the IDE.
    * Assignments are associated with modules; the student can view the assignment list for each module.
        * Ideally, the points received for each assignment should also be visible.
    * Student login info is saved by the plugin (or other arrangement so that it does not need to be re-entered).
    * Support pair submissions
* (Not a "feature" but something that needs to be done:) Explore IJ's forthcoming support for Scala 3.0. Identify what needs to be done in order to make the A+ Courses plugin Scala 3.0 compatible for Fall 2021.

### NICE-TO-HAVE FEATURES:
* Single-click installation of IntelliJ IDEA, the Scala plugin, and the A+ plugin
* Force build at submission? 
* Support custom messages (with "don't show this again") when making submissions:
    * message pops up when about to spend a submission
    * another message for when remaining submissions are low
    * still another message for the final submission
* Zip an IJ module (as opposed to entire project) 
    * Perhaps instead: zip a module as a *project* that contains only that module and its dependencies

### IDEAS THAT HAVE LOWER PRIORITY (FOR NOW)
* Improved module updates: safer updating without destroying students' work and/or possibility to mark an update as "minor" so that people who have modified their copy of the module do not get an update notification 
* Course config can mark modules as being different language-variants (e.g., Finnish and English) of each other. This is reflected in the UI somehow (perhaps by graying out and textually marking any other variants of module that the user has already downloaded).
* **ChatBot**
* Remind students to run their code before submitting?
* Minor UI customizations, e.g.:
    * add "run previous" (Ctrl+Shift+F10) in the Run menu
    * remove Ant tab on the right
    * Open (HTML) in Default Browser could take fewer clicks
    * hide irrelevant menus?
* Support for multiple courses
* New style warnings, customizable by course
* Features that helps teachers, e.g.:
    * Trivially create a fresh project with a particular model-solution module in it
    * Trivially create a fresh project with a particular student-solution module in it
* Compatibility with LSP plugin + Scala Metals? (https://github.com/gtache/intellij-lsp)
* Push course news into IDE
* Logging programming process (key-level data)
* Ebook integration. E.g.:
     * "give me everything I need for Chapter X" (modules + relevant assignments)
     * access to chapters within IDE
     * glossary integration
* REPL improvements. E.g.:
     * warning when module files modified and reload needed
     * "rerun previous sessions's commands" type of feature (similarly to what Eclipse's Scala IDE has)
     * beginner-friendly explanations
     * Pic literals
     * program visualization?
* Improvements to error messages
* Piazza integration?
* Syntax highlighting for RoboSpeak (DSL used in O1)
* Improved Scaladoc integration?
* Debugging assistance
* Extension to other JetBrains IDEs (e.g., PyCharm)?
* Integration of Pastebin-type functionality (A+ Code Vault; cf. TMC plugin for NetBeans)
* Support for code reviews (cf. TMC plugin for NetBeans)
* Etc. Etc. (I'm sure we can come up with any number of things.)
* [Some more ideas](https://github.com/Aalto-LeTech/intellij-plugin/wiki/2020-01-07-Meeting-minutes#features)
* if you have an idea, please add it to the unofficial [idea board](https://github.com/Aalto-LeTech/intellij-plugin/wiki/idea-board) for triage

### FUTURE STUFF

https://docs.google.com/document/d/1aUvnXcTgRq7u8sMKq2XngpJFFjglUyPsOE2edwqyhH0/edit