<!-- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -->
<!-- A1 (SE-2)
-->
# Project: *mvn-fun* - Project Build with *Maven*

<!-- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -->

*Maven* is a popular build-tool for Java. The *"Build Process"* transforms
source code into an executable artifact (for Java, this is a .jar file) that
can be released, distributed, deployed and executed.

Challenges:

1. [*What is a Build Tool?*](#1-what-is-a-build-tool-for)

1. [*Maven in 5 Minutes*](#2-maven-in-5-minutes)

1. [*Build and Run the Project*](#3-build-and-run-the-project)

1. [*Maven Build Lifecycle*](#4-maven-build-lifecycle)

1. [*Build a stand-alone .jar*](#5-build-a-stand-alone-jar)

1. [*Check the project into local git repository*](#6-check-the-project-into-a-local-git-repository)

1. [Import *.vscode* as Git-Submodule](#7-import-vscode-as-git-submodule)

1. [Launch with *Code Runner*](#8-launch-with-code-runner)

1. [*Factorizer.java*](#9-factorizerjava)

1. [*Unit Tests*](#10-unit-tests)

1. [*Javadoc*](#11-javadoc)

1. [Refactor *GroupId* and *ArtifactId*](#12-refactor-groupid-and-artifactid)

1. [*Release*](#13-release)

1. [*Database* Access with *JDBC*](#14-database-access-with-jdbc)

<!-- 
1. [*Push Project to a Remote Repository*](#14-push-project-to-a-remote-repository)

1. [*Build-Process* and *Continuous Integration (CI)*](#15-build-process-and-continuous-integration-ci)
 -->


<!-- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -->

&nbsp;

## 1 What is a *Build Tool* for?

Read the
[summary](https://stackoverflow.com/questions/7249871/what-is-a-build-tool)
and answer questions with 1-3 bullets each:

1. What is the goal of the *"project build process"*?

1. When does the *"project build process"* start and with what result does it end?

1. What are tasks of *"project build"*?

1. Why are build tools or build automation used?

1. Which other build tools exist (other than *Maven*)?

1. What is *Continuous Integration (CI)* (see: section
    [*Build-Process* and *Continuous Integration (CI)*](#13-build-process-and-continuous-integration-ci))?

1. What are *Nightly builds*?


<!-- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -->

&nbsp;

## 2. Maven in 5 Minutes

Perform the
[*Maven in 5 Minutes*](https://maven.apache.org/guides/getting-started/maven-in-five-minutes.html)
challenge, which starts with installing *maven* (or test maven has been installed).
You may write down the start time and end time to see whether you manage the
challenge in 5 minutes.

Test maven:

```sh
mvn --version           # run maven asking for the installed verion
```

Output should be something similar to (know what to when you see *"mvn: command
not found"*):

```
Maven home: C:\opt\maven
Java version: 21, vendor: Oracle Corporation, runtime: C:\Program Files\Java\jdk-21
Default locale: en_US, platform encoding: UTF-8
OS name: "windows 10", version: "10.0", arch: "amd64", family: "windows"
```

Make sure, environment variables *maven* uses have been set matching your system.
See example [*.bashrc*](https://github.com/sgra64/dotfiles/blob/main/.bashrc.path)
to set variables in your *.bashrc* or *.zshrc* (Mac) file.

Type:

```sh
echo $JAVA_HOME         # show the value of the JAVA_HOME environment variable
--> /c/Program Files/Java/jdk-25.0.2

echo $MAVEN_HOME        # show the path where maven is installed on your system
--> /c/opt/maven
```

`cd` to a workspace to create a new *maven* project.

Perform step *"Creating a Project"* of the *Maven in 5 Minutes* tutorial.
It creates a new project: *my-app*.

<!-- 
Create project directory 'my-app' with the demo maven project inside:
    mvn archetype:generate -DgroupId=com.mycompany.app -DartifactId=my-app \
        -DarchetypeArtifactId=maven-archetype-quickstart \
        -DarchetypeVersion=1.5 -DinteractiveMode=false
 -->

`cd` into the project.

```sh
ls -la                  # show the content of the project
```

Output shows a file *pom.xml* and a directory *src*. Directory *.mvn* stores
local *maven* settings (not needed for now):

```
total 8
drwxr-xr-x 1 svgr2 Kein    0 Oct 16 21:25 .
drwxr-xr-x 1 svgr2 Kein    0 Oct 16 21:25 ..
drwxr-xr-x 1 svgr2 Kein    0 Oct 16 21:25 .mvn
-rw-r--r-- 1 svgr2 Kein 3191 Oct 16 21:25 pom.xml   <-- file for the maven build process
drwxr-xr-x 1 svgr2 Kein    0 Oct 16 21:25 src       <-- project source code
```

```sh
find src                # show the source tree
```
```
src
src/main
src/main/java
src/main/java/com
src/main/java/com/mycompany
src/main/java/com/mycompany/app
src/main/java/com/mycompany/app/App.java        <-- Java source file with main()
src/test
src/test/java
src/test/java/com
src/test/java/com/mycompany
src/test/java/com/mycompany/app
src/test/java/com/mycompany/app/AppTest.java    <-- Sample JUnit test file
```

Mind the structure of the *src* tree:

```sh
src/main/java/com/mycompany/app/App.java
^^^^^^^^^^^^^ - - - - - - - - - - - - - - - - - maven path to Java sources

              ^^^^^^^^^^^^^^^^^ - - - - - - - - groupId: 'com.mycompany.app'

                                ^^^^^^^^- - - - class 'App' in package 'com.mycompany.app'
```

Tests mirror the structure under `src/test/java`.

Open file `App.java` in your IDE:

```java
package com.mycompany.app;      // <-- groupId appears as package: 'com.mycompany.app'

/**
 * Hello world!
 */
public class App {
    public static void main(String[] args) {
        System.out.println("Hello World!");
    }
}
```

Open file [*pom.xml*](pom.xml) in your IDE:

```xml
<groupId>com.mycompany.app</groupId>        <!-- groupId    -->
<artifactId>my-app</artifactId>             <!-- artifactId -->
<version>1.0-SNAPSHOT</version>             <!-- version    -->

<properties>
  <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
  <maven.compiler.release>17</maven.compiler.release>
</properties>

<dependencies>
  <!-- two dependencies -->

  <!-- https://mvnrepository.com/artifact/org.junit.jupiter/junit-jupiter-api -->
  <dependency>
    <groupId>org.junit.jupiter</groupId>
    <artifactId>junit-jupiter-api</artifactId>
    <scope>test</scope>     <!--  scope means: dependency effecitv only for tests   -->
                            <!--  no <version> means: 'latest'   -->
  </dependency>

  <!-- https://mvnrepository.com/artifact/org.junit.jupiter/junit-jupiter-params -->
  <dependency>
    <groupId>org.junit.jupiter</groupId>
    <artifactId>junit-jupiter-params</artifactId>
    <scope>test</scope>
  </dependency>
</dependencies>
```


<!-- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -->

&nbsp;

## 3. *Build* and *Run* the Project

Continue with *Maven in 5 Minutes* with step: *Build the Project*.

```sh
mvn compile             # compile the project from 'src' to 'target'
```

A new folder appears in the project directory: `target`. Show the content od the folder
and correlate the location of the compiled class `App.class` unter `target` to the location
of the source file `App.java` in the `src` tree:

```
find target
```
```
target/
target/classes
target/classes/com
target/classes/com/mycompany
target/classes/com/mycompany/app
target/classes/com/mycompany/app/App.class      <-- compiled App.java
target/generated-sources
target/generated-sources/annotations
target/maven-status
target/maven-status/maven-compiler-plugin
target/maven-status/maven-compiler-plugin/compile
target/maven-status/maven-compiler-plugin/compile/default-compile
target/maven-status/maven-compiler-plugin/compile/default-compile/createdFiles.lst
target/maven-status/maven-compiler-plugin/compile/default-compile/inputFiles.lst
```

Run the program from `target/classes`:

```sh
java -cp target/classes com.mycompany.app.App
```
```
Hello World!
```

Package the project:

```sh
mvn package
```

Show the result in `target`:

```sh
ls -la target
```
```
drwxr-xr-x 1    0 Oct 16 21:57 ./
drwxr-xr-x 1    0 Oct 16 21:56 ../
drwxr-xr-x 1    0 Oct 16 21:56 classes/
drwxr-xr-x 1    0 Oct 16 21:56 generated-sources/
drwxr-xr-x 1    0 Oct 16 21:56 generated-test-sources/
drwxr-xr-x 1    0 Oct 16 21:56 maven-archiver/
drwxr-xr-x 1    0 Oct 16 21:56 maven-status/
-rw-r--r-- 1 2751 Oct 16 21:57 my-app-1.0-SNAPSHOT.jar      <-- packaged .jar file
drwxr-xr-x 1    0 Oct 16 21:56 surefire-reports/
drwxr-xr-x 1    0 Oct 16 21:56 test-classes/
```

Run the packaged *.jar* from `target/my-app-1.0-SNAPSHOT.jar` as result
of the *maven* build process:

```sh
java -cp target/my-app-1.0-SNAPSHOT.jar com.mycompany.app.App
```
```
Hello World!
```

&nbsp;

The project can also be built using functions that can be sourced from the
*Code-Runner* launch script
[*.vscode/code-runner.sh*](.vscode/code-runner.sh):

```sh
# source script '.vscode/code-runner.sh'
source .vscode/code-runner.sh
```

The script created functions to compile and run the project from the terminal:

```sh
# compile the project
compile

# run the code
run
```

```
compiling 1 source files...
running: com.mycompany.app.App
Hello World!
```


<!-- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -->

&nbsp;

## 4. Maven Build Lifecycle

Learn about the
[*Maven Build Lifecycle*](https://maven.apache.org/guides/introduction/introduction-to-the-lifecycle.html)
and write down what actions of the following commands perform:

- mvn *validate*
- mvn *compile*
- mvn *test*
- mvn *package*
- mvn *verify*
- mvn *install*
- mvn *deploy*
- mvn *clean*

Maven internally creates *CLASSPATH* from dependencies in *pom.xml*.
Show *CLASSPATH*:

```sh
mvn dependency:build-classpath              # show CLASSPATH and write to file
mvn dependency:build-classpath -Dmdep.outputFile=classpath
cat classpath
```

*CLASSPATH* refers to *.jar* files *maven* downloaded with dependencies
in *pom.xml* from the
[*Maven Repository*](https://mvnrepository.com/). *Maven* caches downloaded
dependencies under a folder `.m2` in the *HOME* directory.


<!-- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -->

&nbsp;

## 5. Build a stand-alone *.jar*

Change the print line from: *"Hello World!"* to: *"Hello Maven!"*.

*"Re-Build"* (recompile and repackage) the resulting artifact:

```sh
mvn clean compile package           # clean the project (remove 'target') and re-build
mvn clean package                   # shorter form (package performs compile, if not compiled)

ls -la target/*.jar
```
```
-rw-r--r-- 1 svgr2 Kein 2751 Oct 16 22:03 target/my-app-1.0-SNAPSHOT.jar
```

The *.jar* includes the compiled class *App.class*:

```sh
jar tfv target/my-app-1.0-SNAPSHOT.jar
```

Output shows the packaged content of the *.jar* file:

```
     0 Thu Oct 16 22:14:14 CEST 2025 META-INF/
   116 Thu Oct 16 22:14:14 CEST 2025 META-INF/MANIFEST.MF
     0 Thu Oct 16 22:14:12 CEST 2025 com/
     0 Thu Oct 16 22:14:12 CEST 2025 com/mycompany/
     0 Thu Oct 16 22:14:12 CEST 2025 com/mycompany/app/
     0 Thu Oct 16 22:14:14 CEST 2025 META-INF/maven/
     0 Thu Oct 16 22:14:14 CEST 2025 META-INF/maven/com.mycompany.app/
     0 Thu Oct 16 22:14:14 CEST 2025 META-INF/maven/com.mycompany.app/my-app/
   549 Thu Oct 16 22:14:12 CEST 2025 com/mycompany/app/App.class
  3659 Thu Oct 16 22:14:00 CEST 2025 META-INF/maven/com.mycompany.app/my-app/pom.xml
    68 Thu Oct 16 22:14:14 CEST 2025 META-INF/maven/com.mycompany.app/my-app/pom.properties
```

Run the resulting *.jar* as a stand-alone program (without classpath `-cp`):

```sh
java -jar target/my-app-1.0-SNAPSHOT.jar
```

An error occurs.:

```
no main manifest attribute, in target/my-app-1.0-SNAPSHOT.jar
```

Google the problem or ask your AI how to solve the problem. Some hints are
[*here*](https://stackoverflow.com/questions/9689793/cant-execute-jar-file-no-main-manifest-attribute).

Answer questions:

1. What is the *MANIFEST* file for?

1. Where is it?

1. How can the prblem be solved?

Inspect the *MANIFEST* file that is currently packaged in the *.jar*:

```sh
jar xf target/my-app-1.0-SNAPSHOT.jar META-INF/MANIFEST.MF &&
    cat META-INF/MANIFEST.MF &&
    rm -rf META-INF
```

Outout is the content of file *MANIFEST.MF* packaged in the *.jar*:

```
Manifest-Version: 1.0
Created-By: Maven JAR Plugin 3.4.2
Build-Jdk-Spec: 25
```

<!-- 
# adjust <mainClass> to: com.mycompany.app.App
# install under <build>:
<build>
  <pluginManagement>
    ...
  </pluginManagement>
  <plugins>
    <plugin>
      <artifactId>maven-jar-plugin</artifactId>
      <version>3.4.2</version>
      <configuration>
          <archive>
          <manifest>
              <addClasspath>true</addClasspath>
              <classpathPrefix>lib/</classpathPrefix>
              <mainClass>com.mycompany.app.App</mainClass>
          </manifest>
          </archive>
      </configuration>
    </plugin>
  </plugins>
</build>
# 
# create patch file:    diff -Naru pom_orig.xml pom.xml > pom.patch
# apply patch:          patch pom.xml < pom.patch
 -->

Fix the problem following the advice from the article, re-build, re-package
and re-run the program:

```sh
mvn clean package                               # clean rebuild and package

java -jar target/my-app-1.0-SNAPSHOT.jar        # re-run
```

The *.jar* file is now executable *"stand-alone"*:

```
Hello World!
```

Check that *MANIFEST.MF* now includes the main-class:

```sh
jar xf target/my-app-1.0-SNAPSHOT.jar META-INF/MANIFEST.MF &&
    cat META-INF/MANIFEST.MF &&
    rm -rf META-INF
```

Outout is the content of file *MANIFEST.MF* packaged in the *.jar*:

```
Manifest-Version: 1.0
Created-By: Maven JAR Plugin 3.4.2
Build-Jdk-Spec: 25
Main-Class: com.mycompany.app.App           <-- main class is now present
```


<!-- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -->

&nbsp;

## 6. Check the Project Into a Local *git* Repository

Create a local *git* repository with an empty root commit. It is useful to have an
empty root commit on a repository to be able to create branches off the root commit
that contain nothing.

1. Next, create [*.gitignore*](https://github.com/sgra64/mvn-fun/blob/main/.gitignore).
    Commit *.gitignore* the *main* branch with message:
    `add .gitignore`.

1. Add two lines to file [*.mvn/jvm.config*](.mvn/jvm.config) to avoid *Java*
    warnings:

    ```sh
    --enable-native-access=ALL-UNNAMED
    --sun-misc-unsafe-memory-access=allow
    ```

1. Commit *pom.xml* and *src* with message:
    `add pom.xml, src`.

1. Remove unwanted content: `git clean -fd`.

Show the *commit log* and make sure it has proper messages. Change if commit
messages don't match:

```
530de68 (HEAD -> main) add pom.xml, src
96b05a4 add .gitignore
02082e3 (tag: root) root commit (empty)
```

Test that commits contain the correct files by comparing to the previous
commit:

```sh
# compare two commits specified by their 'id'
git diff 02082e3..96b05a4 --name-status

# compare two commits relative from 'HEAD'
git diff HEAD~2..HEAD~1 --name-status

# show files that have been changed in the specified commit
git diff-tree --no-commit-id --name-only -r 530de68
```
```
A       .gitignore      <-- '.gitignore' was added in commit '96b05a4'
```

Repeat for the last commit:

```
A       pom.xml
A       src/main/java/com/mycompany/app/App.java
A       src/test/java/com/mycompany/app/AppTest.java
```


<!-- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -->

&nbsp;

## 7. Import *.vscode* as Git-Submodule

[*Git Submodules*](https://git-scm.com/docs/git-submodule)
(read the: [*article*](https://www.freecodecamp.org/news/how-to-use-git-submodules/))
is a mechanism to import content into a project that is maintained outside by
other people/teams in separate *git* repositories .

Git submodules should be imported and maintained on a separate branch *"git-modules"*,
which we create off the *"add .gitignore"* commit of the *main* branch:

```sh
git log --oneline                   # show commit log
```
```
c319e7c (HEAD -> main) add pom.xml, src
841895e add .gitignore                      <-- base new branch 'git-modules' here
368b85b (tag: root) root commit (empty)
```

```sh
git switch -c git-modules root      # use commit-id as base of the new branch
                                    # make sure to use the id from your commit-log

git branch              # show branches that currently exist in the git repository
```
```
* git-modules           <-- new branch 'git-modules' is the active branch (green, plus: '*')
  main
```

The `*` marks the branch that is currently active, which means that this branch
will receive the following commits.

Show the commit-log of the new branch:

```sh
git log --oneline                   # show commit log
```
```
841895e (HEAD -> git-modules) add .gitignore    <-- HEAD is at 'git-modules'
368b85b (tag: root) root commit (empty)
```

Since the commit of file *.gitignore* is the base of the new branch, the
*.gitignore* file is part of the working-tree (the state of the project
directory) of the new branch.

We import *submodule*
[*gitmodule-vscode-mvn-fun*](https://github.com/sgra64/gitmodule-vscode-mvn-fun)
into the project.
*Git-modules* are imported from remote repositories, where their content is
maintained, with the *git submodules add* command.

After import, the *git-submodule* is committed to the *git-modules* branch:

```sh
# import submodule '.vscode' from the remote 'gitmodule-vscode-java.git' repository
git submodule add -f -- https://github.com/sgra64/gitmodule-vscode-spring-boot.git .vscode
```
```
Cloning into 'C:/Sven1/svgr2/workspaces/2-SE/my-app/.vscode'...
remote: Enumerating objects: 9, done.
remote: Counting objects: 100% (9/9), done.
remote: Compressing objects: 100% (8/8), done.
remote: Total 9 (delta 0), reused 9 (delta 0), pack-reused 0 (from 0)
Receiving objects: 100% (9/9), done.
```

A new folder `.vscode` and a new file `.gitmodules` have been created in the
project directory:

```sh
ls -la                      # show new content of the 'se1-play' project directory
```
```
total 29
drwxr-xr-x 1 svgr2 Kein    0 Oct 23 21:54 .
drwxr-xr-x 1 svgr2 Kein    0 Oct 19 11:54 ..
drwxr-xr-x 1 svgr2 Kein    0 Oct 23 21:54 .git
-rw-r--r-- 1 svgr2 Kein 1053 Oct 23 21:49 .gitignore
-rw-r--r-- 1 svgr2 Kein   96 Oct 23 21:54 .gitmodules   <-- new '.gitmodules' file
drwxr-xr-x 1 svgr2 Kein    0 Oct 19 11:54 .mvn
drwxr-xr-x 1 svgr2 Kein    0 Oct 23 21:54 .vscode       <-- new submodule '.vscode'
```

Show the `.gitmodules` file:

```sh
cat .gitmodules             # show content of the '.gitmodules' file
```
```
[submodule ".vscode"]
        path = .vscode
        url = https://github.com/sgra64/gitmodule-vscode-mvn-fun
```

Remove file '.gitmodules' from the tracking index to avoid removal when
switching branches ('.gitmodules' should also appear on the 'main' branch).
Commit the sub-module to branch *git-modules:*

```sh
# remove '.gitmodules' from the tracking index to avoid removal when switching branches
git rm --cached .gitmodules

git commit -m "add git submodule: '.vscode'"
```

The commit-log shows three commits:

```sh
git log --oneline           # show commit log
```
```
7024af9 (HEAD -> git-modules) add git submodule: '.vscode', add .gitmodules
841895e add .gitignore
368b85b (tag: root) root commit (empty)
```

Test that *git-modules* have been registered:

```sh
git submodule               # list registered sub-modules
```
```
 7e94a8c9541506c3deb5a361e45088451589aa63 .vscode (heads/main)
```

Check for updates that may have been published. Git will enter each
*sub-module* and invoke *git pull* asking for updates from the associated
remote repository:

```sh
git submodule foreach git pull
```
```
Entering '.env'
Already up to date.
```

Check for modifications in *sub-modules*:

```sh
git submodule foreach git status
```
```
Entering '.vscode'
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean
```

Switch back to the *main* branch:

```sh
git switch main             # switch back to the main branch
```

Ignore the warning:

```
warning: unable to rmdir '.vscode': Directory not empty
Switched to branch 'main'
```

The current branch is now *main*:

```sh
git branch                  # show current branch
```
```
  git-modules
* main                      <-- 'main' is the active branch (*)
```
<!-- 
Check-out and commit the *.gitmodules* file from the *git-modules* branch:

```sh
git checkout git-modules -- .gitmodules     # check-out '.gitmodules' from branch 'git-modules'
git commit -m "add .git-modules"            # commit with message: "add .git-modules"
```

The commit log now shows three commits:

```sh
git log --oneline           # show commit log
```
```
c787b3e (HEAD -> main) add .git-modules
c319e7c add pom.xml, src
841895e add .gitignore
368b85b (tag: root) root commit (empty)
``` -->

The *.vscode* directory is visible on branch *main* containing
*VSCode* settings:

```sh
ls -la .vscode              # show content of '.vscode'
```
```
total 30
drwxr-xr-x 1 svgr2 Kein    0 Oct 18 01:44 .
drwxr-xr-x 1 svgr2 Kein    0 Oct 18 01:52 ..
-rw-r--r-- 1 svgr2 Kein   32 Oct 18 01:44 .git
-rw-r--r-- 1 svgr2 Kein 2180 Oct 18 01:44 code-runner.sh        <-- Code Runner launch-script
-rw-r--r-- 1 svgr2 Kein 1296 Oct 18 01:44 launch.json           <-- Run-&-Debug launches
-rw-r--r-- 1 svgr2 Kein  896 Oct 18 01:44 launch-terminal.sh    <-- VSCode terminal launches
-rw-r--r-- 1 svgr2 Kein 3467 Oct 18 01:44 settings.json         <-- VSCode project settings file
```


<!-- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -->

&nbsp;

## 8. Launch with *Code Runner*


[*VSCode Code Runner*](https://marketplace.visualstudio.com/items?itemName=formulahendry.code-runner)
is a useful extension to install for *VSCode*.
`<Ctrl> + <Alt> + <N>` quickly launches the program using the launch-script:
[*.vscode/code-runner.sh*](https://github.com/sgra64/gitmodule-vscode-spring-boot).

When *Code Runner* is first launched, the script needs to configure launches
taking several seconds. Two steps are performed:

1. a file `target/.classpath` is created with the *CLASSPATH* generated by
    `mvn dependency:build-classpath` (see *code-runner.sh*) and

1. another file `.vscode/.main-class` is created containing the main-class
    to launch.

Type `<Ctrl> + <Alt> + <N>` triggering *Code Runner* to launch the program.
The terminal section below shows both steps being performed before
the actual launch and with the message *"Hello World!"* appearing:

<img src="https://raw.githubusercontent.com/sgra64/mvn-fun/refs/heads/markup/img/vscode-coderunner-launch-1.png" width="1200"/>

When dependencies are changed in `pom.xml`, file `target/.classpath` must be
updated, which can be achieved by simply deleting it triggering re-build with
the next launch.

The *Code Runner* launch itself is invoked in `settings.json`. The launcher
assumes *bash* is present on your system (`bash -c`). If not, use another shell
to invoke the script:

```json
// VSCode project settings file.
{
    // Java Code-Runner settings
    "code-runner.defaultLanguage": "java",
    "code-runner.clearPreviousOutput": true,
    // "code-runner.runInTerminal": true,
    // 
    "code-runner.executorMap": {
        "java": "bash $workspaceRoot/.vscode/code-runner.sh --run",
        "vmArgs": "-Dfile.encoding=UTF-8"
    },
    // ...
}
```


<!-- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -->

&nbsp;

## 9. *Factorizer.java*

Create a new branch: `factorizer` and make sure you are on the new branch:

```sh
git branch -avv             # show branches
```
```
* factorizer 530de68 add pom.xml, src       <-- (*) marks the currently active branch
  git-modules 7024af9 add git submodule: '.vscode', add .gitmodules
  main       c787b3e add .git-modules
```

The commit log also shows the new branch *factorizer* that it currently
pointing to the last commit of the *main* branch:

```sh
git log --oneline
```

Branches *factorizer* and *main* point to the same commit. HEAD points
to branch *factorizer*:

```
c787b3e (HEAD -> factorizer, main) add pom.xml, src
96b05a4 add .gitignore
02082e3 (tag: root) root commit (empty)
```


&nbsp;

Create a *component* `Factorizer` in package `com.mycompany.app`.
A component implementation has:

- a public interface `Factorizer.java` and

- a non-public implementation class `FactorizerImpl.java`.

- Class `FactorizerImpl.java` implements the *(lazy) singleton* pattern.


*Step 1:* Create a public interface `Factorizer.java` is:

```java
package com.mycompany.app;

import java.util.List;

/**
 * Interface of a singleton component that factorizes numbers
 * into prime factors.
 */
public interface Factorizer {

    /**
     * Method accepts numbers as {@code args} and outputs lines with the
     * number {@code n}, its factors and an indicator whether {@code n} is a
     * prime number.
     * <p>For example:</p>
     * <pre>
     * {@code - n=3 -> [3] (prime number)
     * - n=27 -> [3, 3, 3]
     * - n=1092 -> [2, 2, 3, 7, 13]
     * - n=65536 -> [2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2]
     * - n=10952347 -> [7, 23, 59, 1153]
     * - n=100000039 -> [100000039] (prime number)
     * }
     * </pre>
     * @param args numbers to factorize
     */
    public void run(String[] args);

    /**
     * Method accepts a number {@code n} and returns its factors.
     * @param n number to factorize
     * @return factors
     */
    public List<Integer> factorize(Integer n);

    /**
     * Return reference to singleton instance of (hidden) implementation class
     * that implements the {@link Factorizer} interface.
     * @return reference to instance that implements the {@link Factorizer} interface
     */
    static Factorizer getInstance() {
        return FactorizerImpl.getInstance();
    }
}
```

*Step 2:* Create a non-public implementation class `FactorizerImpl.java` that
implements the *(lazy) singleton* pattern.

```java
package com.mycompany.app;

import java.util.List;


class FactorizerImpl implements Factorizer {

    @Override
    public void run(String[] args) {
        Stream.of(args)
            .forEach(arg -> {
                System.out.println(
                    String.format(" - n=%s -> %s%s", arg, List.of(), " (isPrime)"));
            });
    }

    // auto-fill in remaining methods
}
```

*Step 3:* Change message *"Hello World!"* to *"Hello Factorizer!"* in class
*App.java*.

*Step 4:* Invoke `run(String[] args)` of singleton instance *Factorizer*
in the main-class *App.java* passing command line arguments.


*Step 5:* Create an argument file `.vscode/args` with numbers (*"zehn"* is there
with purpose):

```
3 9 zehn 27 1092 65536 10952347 100000039
```

*Step 6:* Run the code:

```
Hello Factorizer!
 - n=3 -> [] (isPrime)
 - n=9 -> [] (isPrime)
 - n=zehn -> [] (isPrime)
 - n=27 -> [] (isPrime)
 - n=1092 -> [] (isPrime)
 - n=65536 -> [] (isPrime)
 - n=10952347 -> [] (isPrime)
 - n=100000039 -> [] (isPrime)
```


&nbsp;

*Step 7:* If the output above appears, commit with message:
    `"basic args processing working"` to branch *"factorizer"*.


*Step 8:* Implement method *factorize(Integer n)*. Think about a prompt that
may generate the code.

*Step 9:* Change code such that method *factorize(Integer n)* is invoked
and produces the correct output showing label *"(isPrime)"* only for
prime numbers:

```
Hello Factorizer!
 - n=3 -> [3] (isPrime)
 - n=9 -> [3, 3]
 - n=10 -> [2, 5]
 - n=27 -> [3, 3, 3]
 - n=1092 -> [2, 2, 3, 7, 13]
 - n=65536 -> [2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2]
 - n=10952347 -> [7, 23, 59, 1153]
 - n=100000039 -> [100000039] (isPrime)
```

Re-run with more arguments in file `.vscode/args`:

```
3 9 zehn 27 1092 65536 10952347 100000039
sieben 999 349862356 5984503471 6427356727854 64273567346854 
```

Output is:

```
Hello Factorizer!
 - n=3 -> [3] (isPrime)
 - n=9 -> [3, 3]
 - n=10 -> [2, 5]
 - n=27 -> [3, 3, 3]
 - n=1092 -> [2, 2, 3, 7, 13]
 - n=65536 -> [2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2]
 - n=10952347 -> [7, 23, 59, 1153]
 - n=100000039 -> [100000039] (isPrime)
 - n=7 -> [7] (isPrime)
 - n=999 -> [3, 3, 3, 37]
 - n=349862356 -> [2, 2, 87465589]
 - n=5984503471 -> [5984503471] (isPrime)
 - n=6427356727854 -> [2, 3, 179, 5984503471]
 - n=64273567346854 -> [2, 197, 223, 8209, 89113]
```

Changes may be needed in interface method *factorize(n)* to process large
input numbers at the end.


&nbsp;

Consider changes made during this step:

```sh
git status
```
```
On branch factorizer
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   src/main/java/com/mycompany/app/Factorizer.java
        modified:   src/main/java/com/mycompany/app/FactorizerImpl.java

no changes added to commit (use "git add" and/or "git commit -a")
```

Compare changes made to the interface *Factorizer.java*:

```sh
git diff src/main/java/com/mycompany/app/Factorizer.java
```
```diff
diff --git a/src/main/java/com/mycompany/app/Factorizer.java b/src/main/java/com
/mycompany/app/Factorizer.java
index b7f86bc..26164f2 100644
--- a/src/main/java/com/mycompany/app/Factorizer.java
+++ b/src/main/java/com/mycompany/app/Factorizer.java
@@ -31,7 +31,7 @@ public interface Factorizer {
      * @param n number to factorize
      * @return factors
      */
-    public List<Integer> factorize(Integer n);
+    public List<Integer> factorize(Long n);
```


&nbsp;

*Step 10:* If everything works, commit with message:
`"factorize(n) working with args"` to branch *"factorizer"*.

```sh
git log --oneline                               # show commit log
```
```
d9489a2 (HEAD -> factorizer) factorize(n) working with args
443eff0 basic args processing working
838d2f1 (main) add pom.xml, src                 <-- branch 'main' is here
8fe8147 add .gitignore
b57c767 (tag: root) root commit (empty)
```

Show the files that comprise that commit:

```sh
git diff-tree --name-only -r HEAD
```
```
d9489a2204f930a58c971cf6e4f8675ca530b3b7
src/main/java/com/mycompany/app/Factorizer.java
src/main/java/com/mycompany/app/FactorizerImpl.java
```


<!-- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -->

&nbsp;

## 10. Unit Tests

Create JUnit tests for method: `factorize(n)` that test:

1. regular cases: `n=1, n=2, n=3, n=4, n=27, n=65536, n=10952347, n=100000039 (prime number)`.

1. valid corner cases: `n=0, n=2147483646 (MAX_INT-1), n=2147483647 (MAX_INT)` -- corner
    cases test valid input boundaries.

1. (invalid) exception cases: `n=-1, n=-10, n=-2147483648` -- exception cases
    test that the `factorize(int n)` method throw an `IllegalArgumentException`
    with message: `negative argument`.


Create the `FactorizerTests` test class with methods:

```java
package com.mycompany.app;

import java.util.List;
import java.util.stream.Stream;

import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.Order;

import static org.junit.jupiter.api.Assertions.assertTrue;
import static org.junit.jupiter.api.Assertions.assertIterableEquals;

// import org.hamcrest.Matchers;
// import static org.hamcrest.Matchers.containsInAnyOrder;
// import static org.hamcrest.MatcherAssert.assertThat;


public class FactorizerTests {

    /**
     * Object under test: reference to singleton instance of (hidden) implementation class.
     */
    private final Factorizer factorizer = Factorizer.getInstance();

    private List<Integer> expected, actual;
    private long n;


    @Test
    @Order(100)
    void test100_factorize_case_n_is_0() {
        n = 0L;
        actual = factorizer.factorize(n);
        assertTrue(actual.isEmpty());   // factorize(0) -> empty list
    }

    //@Test
    @Order(101)
    void test101_factorize_case_n_is_1() {
        n = 1L;
        ... // factorize(1) -> empty list
    }

    //@Test
    @Order(102)
    void test102_factorize_case_n_is_2() {
        n = 2L;
        expected = List.of(2);
        actual = factorizer.factorize(n);
        assertIterableEquals(expected, actual);   // factorize(2) -> [2]
    }

    //@Test
    @Order(103)
    void test103_factorize_case_n_is_3() {
        n = 3L;
        ... // factorize(3) -> [3]
    }

    //@Test
    @Order(112)
    void test112_factorize_case_n_is_12() {
        n = 12L;
        expected = List.of(3, 2, 2);    // mind order, could also be [2, 3, 2]
        actual = factorizer.factorize(n);
        assertIterableEquals(expected, actual);
        // 
        // use Hamcrest matcher to compare two lists ignoring order
        // assertThat(expected, Matchers.containsInAnyOrder(actual.toArray()));
    }

    /**
     * Test other regular cases: n=1, n=2, n=3, n=4, n=27, n=65536, n=10952347,
     * n=100000039 (prime number).
     */
    //@Test
    @Order(200)
    void test200_factorize_other_regular_cases() {
        //
        Stream.of(1, 2, 3, 4, 27, 65536, 10952347, 100000039)
            .forEach(n -> {
                ...
            });
    }

    /**
     * Test valid corner cases: n=0, n=2147483646 (MAX_INT-1), n=2147483647 (MAX_INT).
     */
    //@Test
    @Order(300)
    void test300_factorize_corner_cases() {
        ...
    }

    /**
     * Test (invalid) exception cases: n=-1, n=-10, n=-2147483648 (-MAX_INT).
     * Exception cases that test that method {@code factorize(int n)} throws
     * {@code IllegalArgumentException} with message: "illegal negative parameter: n".
     */
    //@Test
    @Order(400)
    void test400_factorize_exception_cases() {
        ...
    }
}
```

Run tests in your IDE. Test `test100_factorize_case_n_is_0` should appear and pass (green)
for `n = 0L` returning an empty list of factors.

Next, remove comments from the `//@Test` annotation for test `test101_factorize_case_n_is_1`
and complete the test code for `n = 1L`.

Continue until: `test112_factorize_case_n_is_12`, which factors `n = 12L` yielding factors
`[2, 2, 3]`.

```java
//@Test
@Order(112)
void test112_factorize_case_n_is_12() {
    n = 12L;
    expected = List.of(3, 2, 2);    // mind order, could also be [2, 3, 2]
    actual = factorizer.factorize(n);
    assertIterableEquals(expected, actual);
    // 
    // use Hamcrest matcher to compare two lists ignoring order
    // assertThat(expected, Matchers.containsInAnyOrder(actual.toArray()));
}
```

JUnit's `assertIterableEquals(expected, actual);` compares the two lists in
the given order, which however is `[3, 2, 2]`.

Of course, the order of the *expected* list could be adjusted, but another
factorizer algorithm could return any other order later. Hence, collection
comparison's where any order is accepted (such as for prime factors) should
not depend on the comparison order in tests.

*JUnit* offers a limited set of
[*JUnit Assertions*](https://medium.com/javarevisited/junit-5-assertions-5d360545e3a)
that does not include collection comparisons ignoring order.

[*"Hamcrest"*](https://hamcrest.org/JavaHamcrest) is a popular package with
a comprehensive set of collection (and other) *"matchers"* that provide this
capability.

Baeldung's guide
[*"Testing with Hamcrest"*](https://www.baeldung.com/java-junit-hamcrest-guide)
or the
[*"Hamcrest Tutorial"*](https://hamcrest.org/JavaHamcrest/tutorial)
provide good introductions to *Hamcrest*.

For our *test_012*, instead of *JUnit's* *assertIterableEquals*, we will use
a *Hamcrest matcher*:

```java
    // assertIterableEquals(expected, actual);  // JUnit assertion
    // 
    // use Hamcrest matcher to compare two lists ignoring order
    assertThat(expected, Matchers.containsInAnyOrder(actual.toArray()));
```

Make that change in *test_012*. You will notice that *Hamcrest* imports will
turn red as unresolved references since the *Hamcrest* package is not yet
present in the project.

Include the *Hamcrest* package into the project (version 3.0) and
continue completing tests using the *Hamcrest matcher* for comparing
lists.

Complete unit tests and run in your IDE:

<img src="https://raw.githubusercontent.com/sgra64/mvn-fun/refs/heads/markup/img/vscode-tests.png" width="1200"/>


&nbsp;

Run tests also in the terminal:

```sh
mvn test
```
```
[INFO] -------------------------------------------------------
[INFO]  T E S T S
[INFO] -------------------------------------------------------
[INFO] Running com.mycompany.app.AppTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.153 s -
- in com.mycompany.app.AppTest
[INFO] Running com.mycompany.app.FactorizerTests
[INFO] Tests run: 8, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.078 s -
- in com.mycompany.app.FactorizerTests
[INFO]
[INFO] Results:
[INFO]
[INFO] Tests run: 9, Failures: 0, Errors: 0, Skipped: 0
[INFO]
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  9.450 s
[INFO] Finished at: 2026-04-15T20:51:57+02:00
[INFO] ------------------------------------------------------------------------
```

In article [*My journey to a clear test output in Maven*](https://medium.com/wearewaes/my-journey-to-a-clear-test-output-in-maven-df82fe272249),
author *Fabrício Yamamoto* describes a method to produce more readable output
for running tests. Include the plugin into you `pom.xml`:

```xml
<build>
  <plugins>
      <plugin>
          <artifactId>maven-surefire-plugin</artifactId>
          <version>3.0.0-M7</version>
          <dependencies>
              <dependency>
                  <groupId>me.fabriciorby</groupId>
                  <artifactId>maven-surefire-junit5-tree-reporter</artifactId>
                  <version>1.1.0</version>
              </dependency>
          </dependencies>
          <configuration>
              <reportFormat>plain</reportFormat>
              <consoleOutputReporter>
              <disable>true</disable>
              </consoleOutputReporter>
              <statelessTestsetInfoReporter implementation="org.apache.maven.plugin.surefire.extensions.junit5.JUnit5StatelessTestsetInfoTreeReporterUnicode"/>
          </configuration>
      </plugin>
  </plugins>
</build>
```

Re-run tests:


<img src="https://raw.githubusercontent.com/sgra64/mvn-fun/refs/heads/markup/img/mvn-tests-1.png" width="600"/>
<!-- 
```
[INFO] -------------------------------------------------------
[INFO]  T E S T S
[INFO] -------------------------------------------------------
[INFO] ├─ com.mycompany.app.AppTest - 0.144s
[INFO] │  └─ ✔ shouldAnswerWithTrue - 0.085s
[INFO] ├─ com.mycompany.app.FactorizerTests - 0.071s
[INFO] │  ├─ ✔ test102_factorize_case_n_is_2 - 0.004s
[INFO] │  ├─ ✔ test103_factorize_case_n_is_3 - 0.003s
[INFO] │  ├─ ✔ test112_factorize_case_n_is_12 - 0.02s
[INFO] │  ├─ ✔ test400_factorize_exception_cases - 0.005s
[INFO] │  ├─ ✔ test100_factorize_case_n_is_0 - 0.002s
[INFO] │  ├─ ✔ test300_factorize_corner_cases - 0.005s
[INFO] │  ├─ ✔ test101_factorize_case_n_is_1 - 0.002s
[INFO] │  └─ ✔ test200_factorize_other_regular_cases - 0.003s
[INFO]
[INFO] Results:
[INFO] Tests run: 9, Failures: 0, Errors: 0, Skipped: 0
[INFO]
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  6.728 s
[INFO] Finished at: 2026-04-15T20:59:36+02:00
[INFO] ------------------------------------------------------------------------
```
-->


&nbsp;

The *maven*
[*Surefire Report Plugin*](https://maven.apache.org/surefire/maven-surefire-report-plugin/)
creates test reports.

Add another fragment to `pom.xml` between `</dependencies>` and `<build>`:

```xml
<reporting>
    <plugins>
        <!-- Erzeugt die Quellcode-Referenzen -->
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-jxr-plugin</artifactId>
            <version>3.3.0</version> <!-- Nutze die aktuellste Version -->
        </plugin>
        
        <!-- Dein Report Plugin (z.B. Surefire) -->
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-surefire-report-plugin</artifactId>
            <version>3.1.2</version>
        </plugin>
    </plugins>
</reporting>
```

Create a test report:
<!-- 
mvn site -DgenerateReports=false        # generate .css
 -->
```sh
mvn surefire-report:report              # generate test reports under 'target/surefire-reports'

# open test-report
chrome target/reports/surefire.html     # open test report in browser
```

<img src="https://raw.githubusercontent.com/sgra64/mvn-fun/refs/heads/markup/img/test-report-clean.png" width="600"/>

Test-reports are used during nightly build to inform the team the code base
is clean, which means it builds (no compile errors) and all tests pass.

Errors are reported in the test report as well:
<!-- 
<img src="https://raw.githubusercontent.com/sgra64/mvn-fun/refs/heads/markup/img/test-report-error.png" width="600"/>
 -->

[*Test report*](https://raw.githubusercontent.com/sgra64/mvn-fun/refs/heads/markup/img/test-report-error.png)
with failed test case *test112*.


&nbsp;

When everything works, commit tests to the `factorizer` branch with message
`add unit tests: FactorizerTests.java`:

```sh
git log --oneline                       # show commit log
```
```
1a0504a (HEAD -> factorizer) add unit tests: FactorizerTests.java
d9489a2 factorize(n) working with args
443eff0 basic args processing working
838d2f1 (main) add pom.xml, src                      <-- 'main' branch
8fe8147 add .gitignore
b57c767 (tag: root) root commit (empty)
```


<!-- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -->

&nbsp;

## 11. *Javadoc*

*Javadoc* is *Java's* documentation method and toolset based on
[*Java doc strings*](https://de.wikipedia.org/wiki/Javadoc)
that are included in Java comments.

The `javadoc` compiler parses `.java` files and "*compiles*" HTML documentation
from *Java doc strings*.

Invoke the `javadoc` compiler:

```sh
javadoc -d target/docs -Xdoclint:-missing $(find src/main/java -name '*.java')
```
```
Loading source file src\main\java\com\mycompany\app\App.java...
Loading source file src\main\java\com\mycompany\app\Factorizer.java...
Loading source file src\main\java\com\mycompany\app\FactorizerImpl.java...
Constructing Javadoc information...
Creating destination directory: "target/docs\"
Building index for all the packages and classes...
Standard Doclet version 21+35-LTS-2513
Building tree for all the packages and classes...
Generating target\docs\com\mycompany\app\App.html...
Generating target\docs\com\mycompany\app\Factorizer.html...
Generating target\docs\com\mycompany\app\package-summary.html...
Generating target\docs\com\mycompany\app\package-tree.html...
Generating target\docs\overview-tree.html...
Building index for all classes...
Generating target\docs\allclasses-index.html...
Generating target\docs\allpackages-index.html...
Generating target\docs\index-all.html...
Generating target\docs\search.html...
Generating target\docs\index.html...
Generating target\docs\help-doc.html...
```

Open the HTML in a browser:

```sh
chrome target/docs/index.html
```

<img src="https://raw.githubusercontent.com/sgra64/mvn-fun/refs/heads/markup/img/javadoc-factorizer.png" width="600"/>


<!-- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -->

&nbsp;

## 12. Refactor *GroupId* and *ArtifactId*

Remember what
[*Refactoring*](https://refactoring.guru/refactoring)
is in Software Engineering.

[*Martin Fowler*](https://martinfowler.com/)
has written a book on the topic with *Kent Beck*:
*"Refactoring, Improving the Design of Existing Code (2nd Edition)"*,
Addison-Wesley (2018).

The current package structure: `com.mycompany.app` comes from the initial
*maven* project from the *"Maven-in-Five-Minutes"* tutorial that used:

- `groupId`: *com.mycompany.app* and

- `artifactId`: *my-app*

defined in file [*pom.xml*](pom.xml):

```xml
  <groupId>com.mycompany.app</groupId>
  <artifactId>my-app</artifactId>
  <version>1.0-SNAPSHOT</version>
```

Goal of the refactoring to change: *"com.mycompany.app"* to *"de.factorizer"*
and the resulting artifact from: *"my-app-1.0-SNAPSHOT.jar"* to
`factorizer-1.0-SNAPSHOT.jar`.

The refactoring should be performed on a new branch: `de.factorizer`.

Consider the impact the refactoring will have:

- in *pom.xml*, write down the new [*GAV*]()
    coordinates for *groupId*, *artifactId* and version (same).

- on Java source files under: *src/main/java/com/mycompany*,

- on Java test files under: *src/test/java/com/mycompany*,

- on the final artifact: *my-app-1.0-SNAPSHOT.jar*.

and write down the changes that need to be made.

Create a new branch: `factorizer` off *main*. Make sure you start from
a *"clean working tree"*:

```sh
git status

<create new branch: >
```
```
On branch factorizer
nothing to commit, working tree clean
```

Perform the changes starting with *pom.xml* and then for *src* and
*test* paths.

Rebuild the project and re-run:

```sh
# load classpath file into CLASSPATH environment variable for java
export CLASSPATH=$(cat target/.classpath)

java de.factorizer.App 3 27 1092 65536 10952347 100000039
```

With proper refactoring, output will appear:

```
Hello Factors!
 - n=3 -> [3] (prime number)
 - n=27 -> [3, 3, 3]
 - n=1092 -> [2, 2, 3, 7, 13]
 - n=65536 -> [2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2]
 - n=10952347 -> [7, 23, 59, 1153]
 - n=100000039 -> [100000039] (prime number)
```

The structure of `src` and `target` reflect the refactoring:

```sh
find src                    # show the 'src' structure after refactoring
find target                 # show the 'target' structure after refactoring
```
```
src
src/main
src/main/java
src/main/java/de
src/main/java/de/factorizer
src/main/java/de/factorizer/App.java
src/main/java/de/factorizer/Factorizer.java
src/main/java/de/factorizer/FactorizerImpl.java
src/test
src/test/java
src/test/java/de
src/test/java/de/factorizer
src/test/java/de/factorizer/AppTest.java
```
```
target
target/classes
target/classes/de
target/classes/de/factorizer
target/classes/de/factorizer/App.class
target/classes/de/factorizer/Factorizer.class
target/classes/de/factorizer/FactorizerImpl$Factors.class
target/classes/de/factorizer/FactorizerImpl.class
target/generated-sources
target/generated-sources/annotations
target/maven-status
target/maven-status/maven-compiler-plugin
target/maven-status/maven-compiler-plugin/compile
target/maven-status/maven-compiler-plugin/compile/default-compile
target/maven-status/maven-compiler-plugin/compile/default-compile/createdFiles.lst
target/maven-status/maven-compiler-plugin/compile/default-compile/inputFiles.lst
```

Show the impact of the refactoring on modified files
(aka *"refactoring footprint"*):

```sh
git status                  # show new and modified files
```
```
On branch factorizer
Changes not staged for commit:
  (use "git add/rm <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   pom.xml
        deleted:    src/main/java/com/mycompany/app/App.java
        deleted:    src/main/java/com/mycompany/app/Factorizer.java
        deleted:    src/main/java/com/mycompany/app/FactorizerImpl.java
        deleted:    src/test/java/com/mycompany/app/AppTest.java

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        src/main/java/de/
        src/test/java/de/

no changes added to commit (use "git add" and/or "git commit -a")
```

Commit the changes to the `factorizer` branch and show the commit log:

```sh
git log --oneline           # show the commit log
```
```
c25e65f (HEAD -> factorizer) refactoring to 'de.factorize'
83534b9 factorizer implementation completed
c787b3e (main) add .git-modules                 <-- branch 'main' is here
c319e7c add pom.xml, src
841895e add .gitignore
368b85b (tag: root) root commit (empty)
```

Build and run the *.jar*:

```sh
mvn clean package           # clean build and package .jar

ls -la target/*.jar         # show .jar file
```
```
-rw-r--r-- 1 svgr2 Kein 6327 Oct 17 00:09 target/factorizer-1.0-SNAPSHOT.jar
```

Run the *.jar*:

```sh
java -jar target/factorizer-1.0-SNAPSHOT.jar 3 27 1092 65536 10952347 100000039
```
```
Error: Could not find or load main class com.mycompany.app.App
Caused by: java.lang.ClassNotFoundException: com.mycompany.app.App
```

What could cause the error?

```sh
# show the MANIFEST.MF from the .jar-file
jar xf target/factorizer-1.0-SNAPSHOT.jar META-INF/MANIFEST.MF &&
    cat META-INF/MANIFEST.MF &&
    rm -rf META-INF
```
```
Manifest-Version: 1.0
Created-By: Apache Maven 3.8.6
Built-By: svgr2
Build-Jdk: 21
Main-Class: com.mycompany.app.App       <-- ?
```

How can it be fixed?

Fix the problem, re-build and re-run:

```sh
java -jar target/factorizer-1.0-SNAPSHOT.jar 3 27 1092 65536 10952347 100000039
```

The *.jar* is now working:

```
Hello Factorizer!
 - n=3 -> [3] (prime number)
 - n=27 -> [3, 3, 3]
 - n=1092 -> [2, 2, 3, 7, 13]
 - n=65536 -> [2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2]
 - n=10952347 -> [7, 23, 59, 1153]
 - n=100000039 -> [100000039] (prime number)
```

Unfortunately, we committed a buggy version:

```sh
git log --oneline
```
```
c25e65f (HEAD -> factorizer) refactoring to 'de.factorize'  <-- buggy commit
83534b9 factorizer implementation completed
c787b3e (main) add .git-modules                 <-- branch 'main' is here
c319e7c add pom.xml, src
841895e add .gitignore
368b85b (tag: root) root commit (empty)
```

What can be done?

- Can a commit be *"fixed"* (altered, changed, updated) after it was made?

- Can we simply commit the fix to the *factorizer* branch?

- Can the buggy commit be removed and replaced with the proper one?

- Are there conditions for that? -- Yes, the commit should not yet have been
    published (pushed). Why is that?

Since the commit hasn't been published, try to remove the buggy commit and
replace with the proper one.

After replacement, the proper commit should appear in the commit log with
a changed commit-id:

```sh
git log --oneline
```
```
83d5e39 (HEAD -> factorizer) refactoring to 'de.factorize'
83534b9 factorizer implementation completed
c787b3e (main) add .git-modules                 <-- branch 'main' is here
c319e7c add pom.xml, src
841895e add .gitignore
368b85b (tag: root) root commit (empty)
```


<!-- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -->

&nbsp;

## 13. Release

Create a *release*-branch off the *main*-branch (not branch *factorizer*):

```sh
git switch main                         # switch to 'main' branch

git switch -c release                   # branch new 'release' branch off the 'main' branch

git branch                              # show branches
```

Branches are (with `release` being the current branch):

```
  factorizer
  main
* release           <-- current branch
```

Show the current content of the `release` branch:

```sh
find src                                # show content of the `release` branch
```

The release branch has the structure of the main branch with packages `com.mycompany`.
There are no `Factorizer` and `FactorizerTests` classes:

```
src
src/main
src/main/java
src/main/java/com
src/main/java/com/mycompany
src/main/java/com/mycompany/app
src/main/java/com/mycompany/app/App.java
src/test
src/test/java
src/test/java/com
src/test/java/com/mycompany
src/test/java/com/mycompany/app
src/test/java/com/mycompany/app/AppTest.java
```

Run the program:

```sh
java com.mycompany.app.App 3 27 1092 65536 10952347 100000039
```

Output shows no factorization:

```
Hello world!
```

Change the `version` tag in `pom.xml` from `1.0-SNAPSHOT` to `RELEASE-1.0.0`:

```xml
<version>RELEASE-1.0.0</version>
```

Commit the change to the *release*-branch:

```sh
git add .
git commit -m "update pom.xml with version 'RELEASE-1.0.0'"

git log --oneline           # show new commit on 'release' branch
```
```
fc49946 (HEAD -> release) update pom.xml with version 'RELEASE-1.0.0'
530de68 (main) add pom.xml, src
96b05a4 add .gitignore
02082e3 (tag: root) root commit (empty)
```


&nbsp;

Merge the *factorizer*-branch into the *release*-branch.

<!--
```sh
git merge factorizer-de --squash
```
-->

You will likely see merge conflicts:

```
Auto-merging pom.xml
CONFLICT (content): Merge conflict in pom.xml
Automatic merge failed; fix conflicts and then commit the result.
```

Show the status of the *open merge*:

```sh
git status                  # show the status of the open merge
```
```
On branch release
You have unmerged paths.
  (fix conflicts and run "git commit")
  (use "git merge --abort" to abort the merge)

Changes to be committed:
        deleted:    src/main/java/com/mycompany/app/App.java
        new file:   src/main/java/de/factorizer/App.java
        new file:   src/main/java/de/factorizer/Factorizer.java
        new file:   src/main/java/de/factorizer/FactorizerImpl.java
        renamed:    src/test/java/com/mycompany/app/AppTest.java -> src/test/ja
va/de/factorizer/AppTest.java
        new file:   src/test/java/de/factorizer/FactorizerTests.java

Unmerged paths:
  (use "git add <file>..." to mark resolution)
        both modified:   pom.xml
```


&nbsp;

Fix the merge conflict and re-build and re-package the application:

```sh
mvn clean package

ls -la target/*.jar
```
```
-rw-r--r-- 1 svgr2 Kein 6363 Oct 17 01:12 target/factorizer-RELEASE-1.0.0.jar
```

Make sure the project builds and runs properly before closing the merge:

```sh
mvn clean compile           # clean rebuild before running the code

mvn test                    # run unit tests -> BUILD SUCCESS

java -jar target/factorizer-RELEASE-1.0.0.jar 3 27 1092 65536 10952347 100000039
```
```
Hello Factorizer!
 - n=3 -> [3] (prime number)
 - n=27 -> [3, 3, 3]
 - n=1092 -> [2, 2, 3, 7, 13]
 - n=65536 -> [2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2, 2]
 - n=10952347 -> [7, 23, 59, 1153]
 - n=100000039 -> [100000039] (prime number)
```

Close (commit) the merge with: `merge factorizer, RELEASE-1.0.0`
and show status and commit log:

```sh
git status                          # show the status of the open merge
```
```
On branch release                   # working tree is clean
nothing to commit, working tree clean
```

```sh
git log --oneline --all --graph     # show commit log with branch-graph
```
```
*   8b4f4e0 (HEAD -> release) merge factorizer, RELEASE-1.0.0
|\
| * 19c8646 (factorizer) add unit tests: FactorizerTests.java
| * 86aecee refactoring to 'de.factorize' (with jar working)
| * 83534b9 factorizer implementation completed
* | fc49946 update pom.xml with version 'RELEASE-1.0.0'
|/
* 530de68 (main) add pom.xml, src
* 96b05a4 add .gitignore
* 02082e3 (tag: root) root commit (empty)
```

<img src="https://raw.githubusercontent.com/sgra64/mvn-fun/refs/heads/markup/img/git-log-after-merge.png" width="600"/>


&nbsp;

The resulting commit graph is:

<img src="https://raw.githubusercontent.com/sgra64/mvn-fun/refs/heads/markup/img/git-branches.png" width="600"/>


&nbsp;

Show the structure after the merge with packages `de.factorizer`
and with `Factorizer` and `FactorizerTests` classes:

```sh
find src                                # show content of the `release` branch
```
```
src
src/main
src/main/java
src/main/java/de
src/main/java/de/factorizer
src/main/java/de/factorizer/App.java
src/main/java/de/factorizer/Factorizer.java
src/test
src/test/java
src/test/java/de
src/test/java/de/factorizer
src/test/java/de/factorizer/AppTest.java
src/test/java/de/factorizer/FactorizerTests.java
```

Perform a final test on the *release*-branch:

```sh
mvn clean compile test package          # clean re-build, test and package

mvn site -DgenerateReports=false        # generate test report
mvn surefire-report:report
cat cat target/surefire-reports/de.factorizer.FactorizerTests.txt
```
```
-------------------------------------------------------------------------------
Test set: de.factorizer.FactorizerTests
-------------------------------------------------------------------------------
Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.047 s -- in de.factorizer.FactorizerTests
```

Open the
[*test report*](https://raw.githubusercontent.com/sgra64/mvn-fun/refs/heads/markup/img/test-report-clean.png)
in a browser:

```sh
chrome target/site/surefire-report.html
```

Perform a final run of the created *.jar*:

```sh
java -jar target/factorizer-RELEASE-1.0.0.jar 9 99 999 9999 4999
```
```
Hello Factorizer!
 - n=9 -> [3, 3]
 - n=99 -> [3, 3, 11]
 - n=999 -> [3, 3, 3, 37]
 - n=9999 -> [3, 3, 11, 101]
 - n=4999 -> [4999] (prime number)
```

The final articact: `factorizer-RELEASE-1.0.0.jar` can now be distributed
or pushed to an *artifact repository*:


<!-- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -->

&nbsp;

## 14. *Database* Access with *JDBC*

The final part demonstates the basic use of database access in *Java* using the
[*JDBC (Java Database Connectivity) interface*](https://en.wikipedia.org/wiki/Java_Database_Connectivity).

Add a singleton component class *QueryRunner.java* to the project and add the
invocation to *main()*:

```java
public static void main(String[] args) {
    System.out.println("Hello Freerider!");

    QueryRunner qr = QueryRunner.getInstance();
    qr.runQuery();
}
```

Add the *QueryRunner.java* class:

```java
package com.mycompany.app;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;

/**
 * Class to demonstrate a basic JDBC query.
 */
public class QueryRunner {

    private final String db_url = "jdbc:mysql://localhost:3306/FREERIDER_DB?useSSL=true&serverTimezone=UTC";
    private final String db_user = "root";
    private final String db_password = "";

    private static QueryRunner instance = new QueryRunner();

    private QueryRunner() { }

    public static QueryRunner getInstance() { return instance; }


    final String selectSql = "SELECT ID, MAKE, MODEL, CATEGORY FROM VEHICLE WHERE MAKE = ?";
    // final String insertSql = "INSERT INTO customers (name, balance_eur) VALUES (?, ?)";


    public QueryRunner runQuery() {
        try (Connection conn = DriverManager.getConnection(db_url, db_user, db_password)) {

            TableFormatter tf = new TableFormatter(6, "ID{R,int}", 10, "MAKE", 20, "MODEL").header();
            // 
            // 2. Query with PreparedStatement and ResultSet
            try (PreparedStatement selectStmt = conn.prepareStatement(selectSql)) {
                selectStmt.setString(1, "BMW");

                try (ResultSet rs = selectStmt.executeQuery()) {
                    while (rs.next()) {
                        long id = rs.getLong("ID");
                        String make = rs.getString("MAKE");
                        String model = rs.getString("MODEL");
                        // 
                        tf.line(id, make, model);
                    }
                }
            }
            // 3. Print the result table
            tf.hline().print(System.out, true);

            // // 1. Insert / Update with PreparedStatement
            // try (PreparedStatement insertStmt = conn.prepareStatement(insertSql)) {
            //     insertStmt.setString(1, "Ada Lovelace");
            //     insertStmt.setBigDecimal(2, new java.math.BigDecimal("12.50"));
            //     int rowsInserted = insertStmt.executeUpdate();
            //     System.out.println("Inserted rows: " + rowsInserted);
            // }

        } catch (SQLException e) {
            System.err.println("Database error: " + e.getMessage());
            e.printStackTrace();
        }
        return this;
    }
}
```

Add class *TableFormatter.java*:

```java
package com.mycompany.app;

import java.util.List;
import java.io.IOException;
import java.io.OutputStream;
import java.nio.charset.StandardCharsets;
import java.util.ArrayList;

/**
 * Simple table formatter.
 * Usage: {@code TableFormatter tf = new TableFormatter(6, "ID{R,int}", 10, "MAKE", 20, "MODEL").header();},
 * {@code tf.line(id, make, model);}, {@code tf.hline().print(System.out, true);}
 * <pre>
 * +------+----------+--------------------+
 * |   ID | MAKE     | MODEL              |
 * +------+----------+--------------------+
 * |    5 | BMW      | 320i               |
 * |    6 | BMW      | iX3                |
 * |    7 | BMW      | Z4                 |
 * +------+----------+--------------------+
 * </pre>
 */
public class TableFormatter {

    private record Col(int width, String type, String align, String label) { }

    private final List<Col> columns = new ArrayList<>();
    private final StringBuilder sb = new StringBuilder();
    private final String fmt;

    public TableFormatter(Object... descr) {
        for(int i=2; i < descr.length + 1; i+=2) {
            String type = "String";
            String align = "L";
            String label = (String)descr[i-1];
            String[] spl = label.split("\\{");
            if(spl.length > 1) {
                label = spl[0].trim();
                align = spl[1].trim().substring(0, 1);
                type = spl[1].contains("int")? "int" : type;
            }
            columns.add(new Col((int)descr[i-2], type, align, label));
        }
        sb.append("|");
        columns.forEach(c -> {
            var t = c.type().equals("int")? "d" : "s";
            if(c.align().equals("L")) {
                sb.append(String.format(" %%-%d%s |", c.width()-2, t));
            } else {
                sb.append(String.format(" %%%d%s |", c.width()-2, t));
            }
        });
        this.fmt = sb.append("%n").toString();
        sb.setLength(0);
    }

    public TableFormatter line(Object... args) {
        sb.append(String.format(fmt, args));
        return this;
    }

    public TableFormatter hline() {
        columns.forEach(c -> sb.append("+").append("-".repeat(c.width())));
        sb.append("+\n");
        return this;
    }

    public TableFormatter header() {
        hline();
        columns.forEach(c -> {
            var label = c.label();
            var fill = " ".repeat(Math.max(0, c.width() - label.length() - 1));
            if(c.align.equals("L")) {
                sb.append("| ").append(label).append(fill);
            } else {
                sb.append("|").append(fill).append(label).append(" ");
            }
        });
        sb.append("|\n");
        return hline();
    }

    public void print(OutputStream os, boolean... reset) {
        try {
            os.write(toString(reset).getBytes(StandardCharsets.UTF_8));
            os.flush(); // do not close System.out in a try-with-resources block
        } catch (IOException e) {
            e.printStackTrace();
        }
    }

    public String toString(boolean... reset) {
        var str = sb.toString();
        if(reset.length > 0 && reset[0]) {
            sb.setLength(0);
        }
        return str;
    }
}
```

Compile the project (works):

```sh
compile
```
```
compiling 3 source files...
```

Next, try to run the project. This causes an exception:

```sh
run
```
```
Database error: No suitable driver found for jdbc:mysql://localhost:3306/FREERID
ER_DB?useSSL=true&serverTimezone=UTC
java.sql.SQLException: No suitable driver found for jdbc:mysql://localhost:3306/
FREERIDER_DB?useSSL=true&serverTimezone=UTC
        at java.sql/java.sql.DriverManager.getConnection(DriverManager.java:638)
        at java.sql/java.sql.DriverManager.getConnection(DriverManager.java:199)
        at com.mycompany.app.QueryRunner.runQuery(QueryRunner.java:30)
        at com.mycompany.app.App.main(App.java:17)
```

Try to figure out what the problem is and fix the problem.

```sh
run
```

*QuerRunner* now executes the query and returns the result table:

```sql
SELECT ID, MAKE, MODEL, CATEGORY FROM VEHICLE WHERE MAKE = "BMW"
```

```
Hello Freerider!
+------+----------+--------------------+
|   ID | MAKE     | MODEL              |
+------+----------+--------------------+
|    5 | BMW      | 320i               |
|    6 | BMW      | iX3                |
|    7 | BMW      | Z4                 |
|    8 | BMW      | R 1250 GS          |
|   44 | BMW      | i4                 |
|   45 | BMW      | X1                 |
|   46 | BMW      | F 900 R            |
|   72 | BMW      | 320i               |
|   73 | BMW      | iX3                |
|   74 | BMW      | Z4                 |
|   75 | BMW      | R 1250 GS          |
|  109 | BMW      | i4                 |
|  110 | BMW      | X1                 |
|  111 | BMW      | F 900 R            |
|  122 | BMW      | 320i               |
|  137 | BMW      | R 1250 GS          |
|  140 | BMW      | 320i               |
+------+----------+--------------------+
```


<!-- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -->
<!-- 
&nbsp;

## 14. Push Project to a Remote Repository

Create a new remote repository: `mvn-fun` at *Gitlab* or *GitHub* and push
branches:

- `main`,

- `factorizer`,

- `release`

to the remote repository.

Use your account at
[*BHT GitLab*](https://gitlab.bht-berlin.de/) or
[*GitHub*](https://github.com)
(or another remote repository site) to host the remote repository. -->

<!-- Results should show no errors:

<img src="https://github.com/sgra64/c-fun/blob/markup/img/show-versions-2.png?raw=true" width="800"/> -->


<!-- relative paths work for tags and branches -->
<!-- - Step 1 (tag: [*t0*](https://github.com/sgra64/se1-play/tree/t0)) - -->
<!-- - Step 1 (tag: [*t0*](../../tree/t0)) -
    initial commit with [*.gitignore*](.gitignore) `README.md` files.

- Step 2 (tag: [*t1*](../../tree/t1)) -
    commit with the [*.vscode*](.vscode) settings folder for the *VSCode* IDE.

- Step 3 (tag: [*t2*](../../tree/t2)) -
    commit with `.env.sh`, the script to *source* the project
    (see: setup the project environment).

- Step 4 (tag: [*root*](../../tree/root)) -
    commit with `src`, `tests` and `resources` folders added.

- Step 5: a separate branch: [*libs*](../../tree/libs)
    containing *.jar* - libraries are added that are required by the project. -->

<!-- 
The following steps must be performed by a developer on a laptop
for *onboarding* the project.

- Step 6, section [*Getting the Project*](#getting-the-project-se1-play).

- Step 7, section [*Project Setup*](#project-setup).

- Step 8, section [*Project Build*](#project-build).

- Step 9, section [*Running the Application*](#running-the-application).

- Summary: [*Complete Project Content*](#complete-project-content)
 -->


<!-- 
## 16. *Build-Process* and *Continuous Integration (CI)*


The *build process* transforms source code into an executable artifact (for Java,
this is a *.jar* file) that can be released, distributed, deployed and executed.

The *Build Process*:

- *begins* at the point when source code is present and ready for compilation,

- it *ends* when the executable artifact (the *.jar* file) has been created.

Steps of the *Build Process* are:

1. Acquisition of dependencies (required libraries, packages) -- dependencies
    are aquired transitively including all dependencies required by
    dependencies.

1. Compilation of source code (from `src/main` to `target/classes`).

1. Compilation of Unit tests (from `src/test` to `target/test-classes`).

1. Running Unit tests.

1. Packaging of classes to the *"executable artifact"* as result of the
    *Build Process* (`.class` files from `target/classes` is packaged to
    the final *.jar* `factorizer-1.0-SNAPSHOT.jar`).

Steps of the *Build Process* are associated with *Maven* commands:

1. Dependencies are implicitely acquired with every *Maven* command.

1. `mvn compile`

1. `mvn test-compile`

1. `mvn test`

1. `mvn package`

The *Build Process* should always run without error, particularly before
commits are made. *"Broken build"*, e.g. caused by compile error, need to
be fixed before commit. 

In professional software development, *project builds* are not only performed
on developer's laptops, but also on *build servers*, which are dedicated
server machines that continously and often over-night fetch code from the
source repository and perform build- and test processes (test: perform unit
tests).

*"Broken builds"* or *"tests"* are detected instantly and independently of
developer activity.

Read article by *Robert Sheldon* and *Cameron McKenzie:*
[*"What is a build server?"*](https://www.techtarget.com/searchsoftwarequality/definition/Build-Server)
and understand the concept of
[*Continuous Integration (CI)*]() from the article.


<img src="https://www.techtarget.com/rms/onlineimages/continuous_integration-f.png" width="600"/>

From the article:

<!-- block-quote: put '>' in front -- >
> "The *build server* is a key component of *continuous integration*, which
    is the practice of automatically and regularly integrating code changes
    from multiple developers working with the same codebase.
    *Continuous integration* is typically part of a larger *continuous
    integration/continuous delivery (CI/CD)* framework.
    *Continuous delivery* is concerned with deploying the software to
    *testing*, *staging* and *production* environments."
 -->
