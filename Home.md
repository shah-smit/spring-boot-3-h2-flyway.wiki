Welcome to the spring-boot-3-h2-flyway wiki!


```
#!/bin/bash

# Set the Flyway locations
export SPRING_FLYWAY_LOCATIONS="classpath:db/migration,filesystem:/Users/smitshah/Downloads/external_properties/queries"
export SPRING_PROFILES_ACTIVE="mariadb"
export SPRING_FLYWAY_INITSQLS="ALTER TABLE employee ADD COLUMN BENECITY VARCHAR(100) DEFAULT NULL;"

# Execute the JAR file
java -jar test5.jar
```

If you plan to include a whole new script `SPRING_FLYWAY_LOCATIONS` call it `filesystem:/Users/smitshah/Downloads/external_properties/queries`
then you would need to ensure that files do exist until eternity, or their equivalent is present.

Do not use V1XXX instead use R__ so you can recreate them in the code later, since all R__ gets checksum checked.
