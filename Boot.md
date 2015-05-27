# Boot

The Boot class takes care of starting up all the services as declared in the json config file. It takes care to load the config for the service and only passes the services's config on to the service.

## Example conf.json

```
{
  "services": ["com.deblox.PingVerticle"],
  "com.deblox.PingVerticle": {
    "config_item": "something"
  }
}
```

## Service and Service Config

**services** is a _list_ of classes to start. Each _service_ should have a config item of the same name which will in turn be loaded by Boot before calling deployModule. 

```java
    for (final Object service: config.getArray("services", new JsonArray())) {
        JsonObject serviceConfig = config.getObject(service.toString(), new JsonObject());
        container.deployVerticle(service.toString(), serviceConfig, ...
```