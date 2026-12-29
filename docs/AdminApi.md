# AdminApi

All URIs are relative to *https://try.gopad.eu/api/v1*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**discardDeadLetter**](#discarddeadletter) | **DELETE** /admin/dead-letters/{sequence} | Discard a dead letter for good|
|[**listDeadLetters**](#listdeadletters) | **GET** /admin/dead-letters | Fetch all dead letters of the job queue|
|[**retryDeadLetter**](#retrydeadletter) | **POST** /admin/dead-letters/{sequence}/retry | Put a dead letter back on its queue as a new job|

# **discardDeadLetter**
> Notification discardDeadLetter()


### Example

```typescript
import {
    AdminApi,
    Configuration
} from 'gopadjs';

const configuration = new Configuration();
const apiInstance = new AdminApi(configuration);

let sequence: number; //The sequence of a dead letter (default to undefined)

const { status, data } = await apiInstance.discardDeadLetter(
    sequence
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **sequence** | [**number**] | The sequence of a dead letter | defaults to undefined|


### Return type

**Notification**

### Authorization

[Header](../README.md#Header), [Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Plain success message |  -  |
|**403** | User is not authorized |  -  |
|**404** | Resource not found |  -  |
|**500** | Some internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **listDeadLetters**
> ListDeadLetters200Response listDeadLetters()

Without a sort or with the sort failed_at the queue is read in the order the jobs failed, oldest first or newest first by order, and a page reads no more than the entries it skips and returns. Any other sort (queue, attempts) loads at most the first 5000 entries of the queue into memory, sorts them and pages them, the total is then the number of entries loaded.

### Example

```typescript
import {
    AdminApi,
    Configuration
} from 'gopadjs';

const configuration = new Configuration();
const apiInstance = new AdminApi(configuration);

let sort: string; //Sorting column (optional) (default to undefined)
let order: 'asc' | 'desc'; //Sorting order (optional) (default to 'asc')
let limit: number; //Paging limit (optional) (default to 100)
let offset: number; //Paging offset (optional) (default to 0)

const { status, data } = await apiInstance.listDeadLetters(
    sort,
    order,
    limit,
    offset
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **sort** | [**string**] | Sorting column | (optional) defaults to undefined|
| **order** | [**&#39;asc&#39; | &#39;desc&#39;**]**Array<&#39;asc&#39; &#124; &#39;desc&#39;>** | Sorting order | (optional) defaults to 'asc'|
| **limit** | [**number**] | Paging limit | (optional) defaults to 100|
| **offset** | [**number**] | Paging offset | (optional) defaults to 0|


### Return type

**ListDeadLetters200Response**

### Authorization

[Header](../README.md#Header), [Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | A collection of dead letters |  -  |
|**400** | Failed to parse request |  -  |
|**403** | User is not authorized |  -  |
|**500** | Some internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **retryDeadLetter**
> Notification retryDeadLetter()


### Example

```typescript
import {
    AdminApi,
    Configuration
} from 'gopadjs';

const configuration = new Configuration();
const apiInstance = new AdminApi(configuration);

let sequence: number; //The sequence of a dead letter (default to undefined)

const { status, data } = await apiInstance.retryDeadLetter(
    sequence
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **sequence** | [**number**] | The sequence of a dead letter | defaults to undefined|


### Return type

**Notification**

### Authorization

[Header](../README.md#Header), [Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Plain success message |  -  |
|**403** | User is not authorized |  -  |
|**404** | Resource not found |  -  |
|**500** | Some internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

