# Logback

## Packaging

logback's libs are embedded into the fatJar via the `gradlew dist` command.

## Configuring

edit src/main/resources/logback.xml as per usual.

## Running

You need to delegate the logger class.

```
java -Dorg.vertx.logger-delegate-factory-class-name=org.vertx.java.core.logging.impl.SLF4JLogDelegateFactory -jar build/libs/my-module-1.0.0-final-fat.jar -cp /dir/with/logback/xml -conf /some/conf.json
```
