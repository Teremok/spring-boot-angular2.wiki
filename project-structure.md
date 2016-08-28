```
./
├── gradle                                                            -- gradle wrapper
│   └── wrapper
│       ├── gradle-wrapper.jar
│       └── gradle-wrapper.properties
├── build.gradle                                                      -- root gradle build file
├── gradle.properties                                                 -- gradle build properties
├── gradlew                                                           -- gradle wrapper
├── gradlew.bat                                                       -- gradle wrapper (windows)
├── settings.gradle                                                   -- gradle settings
|
├── backend
│   ├── build.gradle                                                  -- gradle server build
│   └── src
│       ├── main
│       │   ├── java
│       │   │   └── io
│       │   │       └── abnd                                          --- spring-boot (java) code
│       │   │           ├── model
│       │   │           │   └── Message.java
│       │   │           ├── rest
│       │   │           │   └── TestController.java
│       │   │           ├── service
│       │   │           │   ├── impl
│       │   │           │   │   └── TestServiceImpl.java
│       │   │           │   └── intf
│       │   │           │       └── TestService.java
│       │   │           └── SpringBootAngular2Application.java
│       │   └── resources
│       │       └── application.properties                            --- spring-boot properties
│       └── test
│           └── java
│               └── io
│                   └── abnd
│                       └── SpringBootAngular2ApplicationTests.java
├── frontend
│   ├── build.gradle                                                  --- gradle client build
│   ├── config                                                        --- frontend config (webpack, karma, spec)
│   │   ├── helpers.js
│   │   ├── karma.conf.js
│   │   ├── spec-bundle.js
│   │   ├── webpack.common.js
│   │   ├── webpack.dev.js
│   │   ├── webpack.prod.js
│   │   └── webpack.test.js
│   ├── package.json                                                   --- frontend dependencies
│   ├── src
│   │   ├── app
│   │   │   ├── app.component.ts
│   │   │   ├── app.module.ts
│   │   │   ├── app.routes.ts
│   │   │   ├── app.spec.ts                                            --- sample test
│   │   │   ├── bootstrap4
│   │   │   │   ├── bootstrap4.component.html
│   │   │   │   └── bootstrap4.component.ts
│   │   │   ├── hello
│   │   │   │   ├── hello.component.html
│   │   │   │   ├── hello.component.ts
│   │   │   │   └── hello.service.ts
│   │   │   └── home
│   │   │       ├── home.component.html
│   │   │       └── home.component.ts
│   │   ├── custom-typings.d.ts
│   │   ├── index.html
│   │   ├── main.ts
│   │   ├── polyfills.ts                                                --- require new polyfill dependencies here
│   │   ├── sass
│   │   │   └── style.scss
│   │   └── vendor.ts                                                   --- require new vendor dependencies here
│   ├── tsconfig.json                           
│   ├── tslint.json
│   └── webpack.config.js
```