# DeadLetter

A job of the queue that could not be worked, without its payload

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**sequence** | **number** |  | [default to undefined]
**queue** | **string** |  | [default to undefined]
**error** | **string** |  | [default to undefined]
**attempts** | **number** |  | [default to undefined]
**failed_at** | **string** |  | [default to undefined]
**trace_id** | **string** |  | [optional] [default to undefined]
**message_id** | **string** |  | [optional] [default to undefined]
**size** | **number** |  | [default to undefined]

## Example

```typescript
import { DeadLetter } from 'gopadjs';

const instance: DeadLetter = {
    sequence,
    queue,
    error,
    attempts,
    failed_at,
    trace_id,
    message_id,
    size,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
