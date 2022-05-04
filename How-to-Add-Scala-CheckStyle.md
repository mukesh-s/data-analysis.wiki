# Adding scala check style configuration

## Step 1: Update pom config

Add below plugin in you pom config

`<plugin>
            <groupId>org.scalastyle</groupId>
            <artifactId>scalastyle-maven-plugin</artifactId>
            <version>1.0.0</version>
            <configuration>
              <verbose>false</verbose>
              <failOnViolation>true</failOnViolation>
              <includeTestSourceDirectory>true</includeTestSourceDirectory>
              <failOnWarning>false</failOnWarning>
              <sourceDirectory>${project.basedir}/src/main/scala</sourceDirectory>
              <testSourceDirectory>${project.basedir}/src/test/scala</testSourceDirectory>
              <configLocation>${project.basedir}/lib/scalastyle_config.xml</configLocation>
              <outputFile>${project.basedir}/scalastyle-output.xml</outputFile>
              <outputEncoding>UTF-8</outputEncoding>
            </configuration>
            <executions>
              <execution>
                <goals>
                  <goal>check</goal>
                </goals>
              </execution>
            </executions>
          </plugin>`

## Step 2: download style xml and add it to your resources

Add style config file in your resources folder
Download it from here: [scala sytle config](http://www.scalastyle.org/configuration.html)
Update the location of the path in configLocation tag which is present in step 1

## Step 3: Run style check locally

`mvn scalastyle:check -f pom.xml`


