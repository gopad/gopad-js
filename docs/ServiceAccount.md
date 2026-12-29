# ServiceAccount

A non-interactive user for automation

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | A ULID | [default to undefined]
**username** | **string** |  | [default to undefined]
**fullname** | **string** |  | [optional] [default to undefined]
**active** | **boolean** |  | [default to undefined]
**created_at** | **string** |  | [optional] [default to undefined]
**updated_at** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { ServiceAccount } from 'gopadjs';

const instance: ServiceAccount = {
    id,
    username,
    fullname,
    active,
    created_at,
    updated_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
