# ToolWebhookEndpointDtoMethod

Optional HTTP method override for this webhook. Defaults to the integration-level method.

## Example Usage

```java
import co.novu.models.components.ToolWebhookEndpointDtoMethod;

ToolWebhookEndpointDtoMethod value = ToolWebhookEndpointDtoMethod.POST;

// Open enum: use .of() to create instances from custom string values
ToolWebhookEndpointDtoMethod custom = ToolWebhookEndpointDtoMethod.of("custom_value");
```


## Values

| Name    | Value   |
| ------- | ------- |
| `POST`  | POST    |
| `PUT`   | PUT     |
| `PATCH` | PATCH   |