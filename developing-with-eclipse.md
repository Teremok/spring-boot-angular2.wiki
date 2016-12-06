# developing with eclipse

## plugins
* [Buildship Gradle](https://marketplace.eclipse.org/content/buildship-gradle-integration)
* [Spring Tool Suite for Eclipse](https://marketplace.eclipse.org/content/spring-tool-suite-sts-eclipse)

## setup

* import project as gradle
* you may need to convert to spring project
    - `right click project root -> configure -> convert to spring project`
    -  if you don't see the option, then don't worry!

## run with boot dashboard
* [single-server branch](https://github.com/borysn/spring-boot-angular2/tree/single-server)
    * you will need to add `build/generated-web-resources` to build path libraries
    * right click project -> Properties -> Java Build Path -> Libraries -> Add External Class Folder  

## gradle/gulp tasks
* just use Gradle tasks view, and execute tasks
* don't forget about the `gulp_watch` task! 