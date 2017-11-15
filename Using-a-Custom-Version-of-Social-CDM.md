1. Update the `build.gradle`, change `version` to your custom version name:  
`version = '0.0.1.CUSTOM-SNAPSHOT'`  

2. Install the `social-cdm` jar to your local maven repo:  
```
$ git clone https://github.com/gitwrecked/social-cdm.git
$ cd social-cdm
$ ./gradlew publishToMavenLocal 
```

3. Verify it was installed properly by checking your m2 repo for the new jar:  
`ls ~/.m2/repository/com/gitwrecked/social/social-cdm/0.0.1.CUSTOM-SNAPSHOT`

4. For downstream projects, ensure `mavenLocal()` is one of the repositories listed in `build.gradle`, preferably the last one.
 
5. Include the new version in the `build.gradle` in downstream projects:  
`compile "com.gitwrecked.social:social-cdm:0.0.1.CUSTOM-SNAPSHOT"` 
   
