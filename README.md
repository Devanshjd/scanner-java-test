# Scanner test: Java files
Old packages on purpose, to test what security scanners read. Do not use this in a real project.

| File | Package |
|---|---|
| `package-lock.json` | lodash 4.17.20 (control) |
| `pom.xml` | log4j-core 2.14.1 |
| `pom.xml` | gson 2.8.5, version set in a property |
| `fixed-version/pom.xml` | commons-io 2.6 |
| `property-version/pom.xml` | commons-text 1.9, version set in a property |
| `shared-list-same-file/pom.xml` | commons-beanutils 1.9.3, version in `dependencyManagement` |
| `shared-list-child/pom.xml` | commons-fileupload 1.4, version in the parent file `shared-list-parent/pom.xml` |
| `gradle-lock/gradle.lockfile` | jackson-databind 2.9.10 |
