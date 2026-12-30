# Agents.Integrations

## Overview

### Available Operations

* [create](#create) - Create an agent integration
* [list](#list) - List agent integrations
* [update](#update) - Update an agent integration
* [delete](#delete) - Delete an agent integration
* [callPlatformApi](#callplatformapi) - Call the platform's API through an agent integration
* [subscribeToThread](#subscribetothread) - Make the agent follow a thread

## create

Create a link between an agent (by identifier) and an integration (by integration **identifier**, not the internal _id).

### Example Usage

<!-- UsageSnippet language="java" operationID="AgentIntegrationsController_addAgentIntegration" method="post" path="/v1/agents/{identifier}/integrations" -->
```java
package hello.world;

import co.novu.Novu;
import co.novu.models.components.AddAgentIntegrationRequestDto;
import co.novu.models.errors.ErrorDto;
import co.novu.models.errors.ValidationErrorDto;
import co.novu.models.operations.AgentIntegrationsControllerAddAgentIntegrationResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws ErrorDto, ValidationErrorDto, Exception {

        Novu sdk = Novu.builder()
                .secretKey("YOUR_SECRET_KEY_HERE")
            .build();

        AgentIntegrationsControllerAddAgentIntegrationResponse res = sdk.agents().integrations().create()
                .identifier("<value>")
                .novuAnalyticsSource("<value>")
                .body(AddAgentIntegrationRequestDto.builder()
                    .build())
                .call();

        if (res.agentIntegrationResponseDto().isPresent()) {
            System.out.println(res.agentIntegrationResponseDto().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                 | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `identifier`                                                                              | *String*                                                                                  | :heavy_check_mark:                                                                        | N/A                                                                                       |
| `novuAnalyticsSource`                                                                     | *String*                                                                                  | :heavy_check_mark:                                                                        | N/A                                                                                       |
| `idempotencyKey`                                                                          | *Optional\<String>*                                                                       | :heavy_minus_sign:                                                                        | A header for idempotency purposes                                                         |
| `body`                                                                                    | [AddAgentIntegrationRequestDto](../../models/components/AddAgentIntegrationRequestDto.md) | :heavy_check_mark:                                                                        | N/A                                                                                       |

### Response

**[AgentIntegrationsControllerAddAgentIntegrationResponse](../../models/operations/AgentIntegrationsControllerAddAgentIntegrationResponse.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| models/errors/ErrorDto            | 414                               | application/json                  |
| models/errors/ErrorDto            | 400, 401, 403, 405, 409, 413, 415 | application/json                  |
| models/errors/ValidationErrorDto  | 422                               | application/json                  |
| models/errors/ErrorDto            | 500                               | application/json                  |
| models/errors/APIException        | 4XX, 5XX                          | \*/\*                             |

## list

Retrieve integration links for an agent identified by its external identifier. Supports cursor pagination via **after**, **before**, **limit**, **orderBy**, and **orderDirection**.

### Example Usage

<!-- UsageSnippet language="java" operationID="AgentIntegrationsController_listAgentIntegrations" method="get" path="/v1/agents/{identifier}/integrations" -->
```java
package hello.world;

import co.novu.Novu;
import co.novu.models.errors.ErrorDto;
import co.novu.models.errors.ValidationErrorDto;
import co.novu.models.operations.AgentIntegrationsControllerListAgentIntegrationsRequest;
import co.novu.models.operations.AgentIntegrationsControllerListAgentIntegrationsResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws ErrorDto, ValidationErrorDto, Exception {

        Novu sdk = Novu.builder()
                .secretKey("YOUR_SECRET_KEY_HERE")
            .build();

        AgentIntegrationsControllerListAgentIntegrationsRequest req = AgentIntegrationsControllerListAgentIntegrationsRequest.builder()
                .identifier("<value>")
                .limit(10d)
                .build();

        AgentIntegrationsControllerListAgentIntegrationsResponse res = sdk.agents().integrations().list()
                .request(req)
                .call();

        if (res.listAgentIntegrationsResponseDto().isPresent()) {
            System.out.println(res.listAgentIntegrationsResponseDto().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                                                                     | Type                                                                                                                                          | Required                                                                                                                                      | Description                                                                                                                                   |
| --------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| `request`                                                                                                                                     | [AgentIntegrationsControllerListAgentIntegrationsRequest](../../models/operations/AgentIntegrationsControllerListAgentIntegrationsRequest.md) | :heavy_check_mark:                                                                                                                            | The request object to use for the request.                                                                                                    |

### Response

**[AgentIntegrationsControllerListAgentIntegrationsResponse](../../models/operations/AgentIntegrationsControllerListAgentIntegrationsResponse.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| models/errors/ErrorDto            | 414                               | application/json                  |
| models/errors/ErrorDto            | 400, 401, 403, 405, 409, 413, 415 | application/json                  |
| models/errors/ValidationErrorDto  | 422                               | application/json                  |
| models/errors/ErrorDto            | 500                               | application/json                  |
| models/errors/APIException        | 4XX, 5XX                          | \*/\*                             |

## update

Update which integration a link points to (by integration **identifier**, not the internal _id), and which platform events Novu forwards to the agent bridge as `onPlatformEvent`.

### Example Usage

<!-- UsageSnippet language="java" operationID="AgentIntegrationsController_updateAgentIntegration" method="patch" path="/v1/agents/{identifier}/integrations/{agentIntegrationId}" -->
```java
package hello.world;

import co.novu.Novu;
import co.novu.models.components.AgentIntegrationPlatformEventsDto;
import co.novu.models.components.UpdateAgentIntegrationRequestDto;
import co.novu.models.errors.ErrorDto;
import co.novu.models.errors.ValidationErrorDto;
import co.novu.models.operations.AgentIntegrationsControllerUpdateAgentIntegrationResponse;
import java.lang.Exception;
import java.util.List;

public class Application {

    public static void main(String[] args) throws ErrorDto, ValidationErrorDto, Exception {

        Novu sdk = Novu.builder()
                .secretKey("YOUR_SECRET_KEY_HERE")
            .build();

        AgentIntegrationsControllerUpdateAgentIntegrationResponse res = sdk.agents().integrations().update()
                .identifier("<value>")
                .agentIntegrationId("<id>")
                .body(UpdateAgentIntegrationRequestDto.builder()
                    .platformEvents(AgentIntegrationPlatformEventsDto.builder()
                        .forward(List.of(
                            "link_shared"))
                        .build())
                    .build())
                .call();

        if (res.agentIntegrationResponseDto().isPresent()) {
            System.out.println(res.agentIntegrationResponseDto().get());
        }
    }
}
```

### Parameters

| Parameter                                                                                       | Type                                                                                            | Required                                                                                        | Description                                                                                     |
| ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| `identifier`                                                                                    | *String*                                                                                        | :heavy_check_mark:                                                                              | N/A                                                                                             |
| `agentIntegrationId`                                                                            | *String*                                                                                        | :heavy_check_mark:                                                                              | N/A                                                                                             |
| `idempotencyKey`                                                                                | *Optional\<String>*                                                                             | :heavy_minus_sign:                                                                              | A header for idempotency purposes                                                               |
| `body`                                                                                          | [UpdateAgentIntegrationRequestDto](../../models/components/UpdateAgentIntegrationRequestDto.md) | :heavy_check_mark:                                                                              | N/A                                                                                             |

### Response

**[AgentIntegrationsControllerUpdateAgentIntegrationResponse](../../models/operations/AgentIntegrationsControllerUpdateAgentIntegrationResponse.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| models/errors/ErrorDto            | 414                               | application/json                  |
| models/errors/ErrorDto            | 400, 401, 403, 405, 409, 413, 415 | application/json                  |
| models/errors/ValidationErrorDto  | 422                               | application/json                  |
| models/errors/ErrorDto            | 500                               | application/json                  |
| models/errors/APIException        | 4XX, 5XX                          | \*/\*                             |

## delete

Delete a specific agent-integration link by its document id.

### Example Usage

<!-- UsageSnippet language="java" operationID="AgentIntegrationsController_removeAgentIntegration" method="delete" path="/v1/agents/{identifier}/integrations/{agentIntegrationId}" -->
```java
package hello.world;

import co.novu.Novu;
import co.novu.models.errors.ErrorDto;
import co.novu.models.errors.ValidationErrorDto;
import co.novu.models.operations.AgentIntegrationsControllerRemoveAgentIntegrationResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws ErrorDto, ValidationErrorDto, Exception {

        Novu sdk = Novu.builder()
                .secretKey("YOUR_SECRET_KEY_HERE")
            .build();

        AgentIntegrationsControllerRemoveAgentIntegrationResponse res = sdk.agents().integrations().delete()
                .identifier("<value>")
                .agentIntegrationId("<id>")
                .call();

        // handle response
    }
}
```

### Parameters

| Parameter                         | Type                              | Required                          | Description                       |
| --------------------------------- | --------------------------------- | --------------------------------- | --------------------------------- |
| `identifier`                      | *String*                          | :heavy_check_mark:                | N/A                               |
| `agentIntegrationId`              | *String*                          | :heavy_check_mark:                | N/A                               |
| `idempotencyKey`                  | *Optional\<String>*               | :heavy_minus_sign:                | A header for idempotency purposes |

### Response

**[AgentIntegrationsControllerRemoveAgentIntegrationResponse](../../models/operations/AgentIntegrationsControllerRemoveAgentIntegrationResponse.md)**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| models/errors/ErrorDto            | 414                               | application/json                  |
| models/errors/ErrorDto            | 400, 401, 403, 405, 409, 413, 415 | application/json                  |
| models/errors/ValidationErrorDto  | 422                               | application/json                  |
| models/errors/ErrorDto            | 500                               | application/json                  |
| models/errors/APIException        | 4XX, 5XX                          | \*/\*                             |

## callPlatformApi

Calls the chat platform's own API (e.g. Slack `chat.unfurl`) with the credentials Novu holds for the integration. The platform's status and body come back unchanged. Available for agents connected through your own app, behind platform events.

### Example Usage

<!-- UsageSnippet language="java" operationID="PlatformApiController_callPlatformApi" method="post" path="/v1/agents/{identifier}/integrations/{integrationIdentifier}/platform-api" -->
```java
package hello.world;

import co.novu.Novu;
import co.novu.models.components.PlatformApiProxyRequestDto;
import co.novu.models.components.PlatformApiProxyRequestDtoMethod;
import co.novu.models.errors.ErrorDto;
import co.novu.models.errors.ValidationErrorDto;
import co.novu.models.operations.PlatformApiControllerCallPlatformApiResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws ErrorDto, ValidationErrorDto, Exception {

        Novu sdk = Novu.builder()
                .secretKey("YOUR_SECRET_KEY_HERE")
            .build();

        PlatformApiControllerCallPlatformApiResponse res = sdk.agents().integrations().callPlatformApi()
                .identifier("<value>")
                .integrationIdentifier("<value>")
                .body(PlatformApiProxyRequestDto.builder()
                    .method(PlatformApiProxyRequestDtoMethod.POST)
                    .path("/chat.unfurl")
                    .build())
                .call();

        if (res.platformApiProxyResponseDto().isPresent()) {
            System.out.println(res.platformApiProxyResponseDto().get());
        }
    }
}
```

### Parameters

| Parameter                                                                           | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `identifier`                                                                        | *String*                                                                            | :heavy_check_mark:                                                                  | Agent identifier.                                                                   |
| `integrationIdentifier`                                                             | *String*                                                                            | :heavy_check_mark:                                                                  | Integration identifier.                                                             |
| `idempotencyKey`                                                                    | *Optional\<String>*                                                                 | :heavy_minus_sign:                                                                  | A header for idempotency purposes                                                   |
| `body`                                                                              | [PlatformApiProxyRequestDto](../../models/components/PlatformApiProxyRequestDto.md) | :heavy_check_mark:                                                                  | N/A                                                                                 |

### Response

**[PlatformApiControllerCallPlatformApiResponse](../../models/operations/PlatformApiControllerCallPlatformApiResponse.md)**

### Errors

| Error Type                             | Status Code                            | Content Type                           |
| -------------------------------------- | -------------------------------------- | -------------------------------------- |
| models/errors/ErrorDto                 | 414                                    | application/json                       |
| models/errors/ErrorDto                 | 400, 401, 403, 404, 405, 409, 413, 415 | application/json                       |
| models/errors/ValidationErrorDto       | 422                                    | application/json                       |
| models/errors/ErrorDto                 | 500                                    | application/json                       |
| models/errors/APIException             | 4XX, 5XX                               | \*/\*                                  |

## subscribeToThread

Starts a conversation from a channel message that did not mention the agent. The message goes to `onMessage`, and so does every later message in its thread, whatever the reply policy. Subscribing to the same message again does nothing. Slack only, for agents connected through your own app, behind platform events.

### Example Usage

<!-- UsageSnippet language="java" operationID="ThreadSubscriptionsController_subscribeToThread" method="post" path="/v1/agents/{identifier}/integrations/{integrationIdentifier}/thread-subscriptions" -->
```java
package hello.world;

import co.novu.Novu;
import co.novu.models.components.SubscribeToThreadRequestDto;
import co.novu.models.errors.ErrorDto;
import co.novu.models.errors.ValidationErrorDto;
import co.novu.models.operations.ThreadSubscriptionsControllerSubscribeToThreadResponse;
import java.lang.Exception;

public class Application {

    public static void main(String[] args) throws ErrorDto, ValidationErrorDto, Exception {

        Novu sdk = Novu.builder()
                .secretKey("YOUR_SECRET_KEY_HERE")
            .build();

        ThreadSubscriptionsControllerSubscribeToThreadResponse res = sdk.agents().integrations().subscribeToThread()
                .identifier("<value>")
                .integrationIdentifier("<value>")
                .body(SubscribeToThreadRequestDto.builder()
                    .channelId("C0123456789")
                    .messageId("1735290000.000100")
                    .build())
                .call();

        if (res.subscribeToThreadResponseDto().isPresent()) {
            System.out.println(res.subscribeToThreadResponseDto().get());
        }
    }
}
```

### Parameters

| Parameter                                                                             | Type                                                                                  | Required                                                                              | Description                                                                           |
| ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| `identifier`                                                                          | *String*                                                                              | :heavy_check_mark:                                                                    | Agent identifier.                                                                     |
| `integrationIdentifier`                                                               | *String*                                                                              | :heavy_check_mark:                                                                    | Integration identifier.                                                               |
| `idempotencyKey`                                                                      | *Optional\<String>*                                                                   | :heavy_minus_sign:                                                                    | A header for idempotency purposes                                                     |
| `body`                                                                                | [SubscribeToThreadRequestDto](../../models/components/SubscribeToThreadRequestDto.md) | :heavy_check_mark:                                                                    | N/A                                                                                   |

### Response

**[ThreadSubscriptionsControllerSubscribeToThreadResponse](../../models/operations/ThreadSubscriptionsControllerSubscribeToThreadResponse.md)**

### Errors

| Error Type                             | Status Code                            | Content Type                           |
| -------------------------------------- | -------------------------------------- | -------------------------------------- |
| models/errors/ErrorDto                 | 414                                    | application/json                       |
| models/errors/ErrorDto                 | 400, 401, 403, 404, 405, 409, 413, 415 | application/json                       |
| models/errors/ValidationErrorDto       | 422                                    | application/json                       |
| models/errors/ErrorDto                 | 500                                    | application/json                       |
| models/errors/APIException             | 4XX, 5XX                               | \*/\*                                  |