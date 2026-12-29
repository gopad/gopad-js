# AuthIssuer

An OpenID Connect issuer a client can sign in at

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** |  | [default to undefined]
**display** | **string** |  | [optional] [default to undefined]
**icon** | **string** |  | [optional] [default to undefined]
**issuer** | **string** |  | [default to undefined]
**client_id** | **string** |  | [default to undefined]
**scopes** | **Array&lt;string&gt;** |  | [optional] [default to undefined]

## Example

```typescript
import { AuthIssuer } from 'gopadjs';

const instance: AuthIssuer = {
    name,
    display,
    icon,
    issuer,
    client_id,
    scopes,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
