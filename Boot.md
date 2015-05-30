# Boot

The Boot class takes care of starting up all the services as declared in the json config file. It takes care to load the config for the service and only passes the services's config on to the service.

## Example conf.json

```
{
  "environment": "production",
  "services": ["com.deblox.myproject.PingVerticle"],
  "com.deblox.myproject.PingVerticle": {
    "config": {
      "foo": "bar",
      "baz": {}
    },
    "worker": false,
    "multiThreaded": false,
    "isolationGroup": null,
    "ha": false,
    "extraClasspath": null,
    "instances": 1,
    "redeploy": true,
    "redeployScanPeriod": 250,
    "redeployGracePeriod": 1000
  }
}
```

## Service and Service Config

**services** is a _list_ of classes to start. Each _service_ should have a config item of the same name which will in turn be loaded by Boot before calling deployModule. 

see [Boot.java](https://github.com/unixunion/deblox-vertx-template/blob/master/src/main/java/com/deblox/Boot.java)