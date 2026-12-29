# AccessToken

An access token without its secret

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | A ULID | [default to undefined]
**name** | **string** |  | [default to undefined]
**prefix** | **string** |  | [default to undefined]
**scope** | **string** |  | [default to undefined]
**expires_at** | **string** |  | [optional] [default to undefined]
**last_used_at** | **string** |  | [optional] [default to undefined]
**created_at** | **string** |  | [default to undefined]

## Example

```typescript
import { AccessToken } from 'gopadjs';

const instance: AccessToken = {
    id,
    name,
    prefix,
    scope,
    expires_at,
    last_used_at,
    created_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
