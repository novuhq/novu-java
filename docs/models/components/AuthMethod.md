# AuthMethod

Twilio: `apiKey` authenticates with `apiKey` (API Key SID) and `secretKey` (API Key Secret) on behalf of `accountSid`. When omitted, `token` (Auth Token) is used. Amazon SES: `smtp` sends through SES SMTP with `user` and `password` (SMTP credentials) at `host`, or at the region's SES SMTP endpoint. When omitted, `apiKey` and `secretKey` (IAM access key) are used.

## Example Usage

```java
import co.novu.models.components.AuthMethod;

AuthMethod value = AuthMethod.API_KEY;

// Open enum: use .of() to create instances from custom string values
AuthMethod custom = AuthMethod.of("custom_value");
```


## Values

| Name      | Value     |
| --------- | --------- |
| `API_KEY` | apiKey    |
| `SMTP`    | smtp      |