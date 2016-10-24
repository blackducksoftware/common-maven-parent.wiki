In order to use this parent pom in your project you will need to include the following in your child pom:
```
  <parent>
    <groupId>com.blackducksoftware.integration</groupId>
    <artifactId>common-maven-parent</artifactId>
    <version>1.2.0</version>
    <relativePath>../common-maven-parent</relativePath>
  </parent>
```

(the relative path is optional)