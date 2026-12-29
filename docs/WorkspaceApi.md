# WorkspaceApi

All URIs are relative to *https://try.gopad.eu/api/v1*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**createWorkspace**](#createworkspace) | **POST** /workspaces | Create a new workspace|
|[**createWorkspaceDocument**](#createworkspacedocument) | **POST** /workspaces/{workspace_id}/documents | Create a new document in a workspace|
|[**deleteWorkspace**](#deleteworkspace) | **DELETE** /workspaces/{workspace_id} | Delete a specific workspace|
|[**deleteWorkspaceDocument**](#deleteworkspacedocument) | **DELETE** /workspaces/{workspace_id}/documents/{document_id} | Delete a specific document of a workspace|
|[**listWorkspaceDocuments**](#listworkspacedocuments) | **GET** /workspaces/{workspace_id}/documents | Fetch all documents of a workspace|
|[**listWorkspaces**](#listworkspaces) | **GET** /workspaces | Fetch all available workspaces|
|[**showWorkspace**](#showworkspace) | **GET** /workspaces/{workspace_id} | Fetch a specific workspace|
|[**showWorkspaceDocument**](#showworkspacedocument) | **GET** /workspaces/{workspace_id}/documents/{document_id} | Fetch a specific document of a workspace|
|[**updateWorkspace**](#updateworkspace) | **PUT** /workspaces/{workspace_id} | Update a specific workspace|
|[**updateWorkspaceDocument**](#updateworkspacedocument) | **PUT** /workspaces/{workspace_id}/documents/{document_id} | Update a specific document of a workspace|

# **createWorkspace**
> Workspace createWorkspace(createGroupRequest)


### Example

```typescript
import {
    WorkspaceApi,
    Configuration,
    CreateGroupRequest
} from 'gopadjs';

const configuration = new Configuration();
const apiInstance = new WorkspaceApi(configuration);

let createGroupRequest: CreateGroupRequest; //The workspace data to create

const { status, data } = await apiInstance.createWorkspace(
    createGroupRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **createGroupRequest** | **CreateGroupRequest**| The workspace data to create | |


### Return type

**Workspace**

### Authorization

[Header](../README.md#Header), [Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | The details for a workspace |  -  |
|**400** | Failed to parse request |  -  |
|**403** | User is not authorized |  -  |
|**422** | Failed to validate request |  -  |
|**500** | Some internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **createWorkspaceDocument**
> Document createWorkspaceDocument(createWorkspaceDocumentRequest)


### Example

```typescript
import {
    WorkspaceApi,
    Configuration,
    CreateWorkspaceDocumentRequest
} from 'gopadjs';

const configuration = new Configuration();
const apiInstance = new WorkspaceApi(configuration);

let workspaceId: string; //A workspace identifier or slug (default to undefined)
let createWorkspaceDocumentRequest: CreateWorkspaceDocumentRequest; //The document data to create

const { status, data } = await apiInstance.createWorkspaceDocument(
    workspaceId,
    createWorkspaceDocumentRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **createWorkspaceDocumentRequest** | **CreateWorkspaceDocumentRequest**| The document data to create | |
| **workspaceId** | [**string**] | A workspace identifier or slug | defaults to undefined|


### Return type

**Document**

### Authorization

[Header](../README.md#Header), [Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | The details for a document |  -  |
|**400** | Failed to parse request |  -  |
|**403** | User is not authorized |  -  |
|**404** | Resource not found |  -  |
|**422** | Failed to validate request |  -  |
|**500** | Some internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **deleteWorkspace**
> Notification deleteWorkspace()


### Example

```typescript
import {
    WorkspaceApi,
    Configuration
} from 'gopadjs';

const configuration = new Configuration();
const apiInstance = new WorkspaceApi(configuration);

let workspaceId: string; //A workspace identifier or slug (default to undefined)

const { status, data } = await apiInstance.deleteWorkspace(
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | A workspace identifier or slug | defaults to undefined|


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
|**400** | Failed to parse request |  -  |
|**500** | Some internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **deleteWorkspaceDocument**
> Notification deleteWorkspaceDocument()


### Example

```typescript
import {
    WorkspaceApi,
    Configuration
} from 'gopadjs';

const configuration = new Configuration();
const apiInstance = new WorkspaceApi(configuration);

let workspaceId: string; //A workspace identifier or slug (default to undefined)
let documentId: string; //A document identifier or slug (default to undefined)

const { status, data } = await apiInstance.deleteWorkspaceDocument(
    workspaceId,
    documentId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | A workspace identifier or slug | defaults to undefined|
| **documentId** | [**string**] | A document identifier or slug | defaults to undefined|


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
|**400** | Failed to parse request |  -  |
|**500** | Some internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **listWorkspaceDocuments**
> ListWorkspaceDocuments200Response listWorkspaceDocuments()


### Example

```typescript
import {
    WorkspaceApi,
    Configuration
} from 'gopadjs';

const configuration = new Configuration();
const apiInstance = new WorkspaceApi(configuration);

let workspaceId: string; //A workspace identifier or slug (default to undefined)
let search: string; //Search query (optional) (default to undefined)
let sort: string; //Sorting column (optional) (default to undefined)
let order: 'asc' | 'desc'; //Sorting order (optional) (default to 'asc')
let limit: number; //Paging limit (optional) (default to 100)
let offset: number; //Paging offset (optional) (default to 0)

const { status, data } = await apiInstance.listWorkspaceDocuments(
    workspaceId,
    search,
    sort,
    order,
    limit,
    offset
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | A workspace identifier or slug | defaults to undefined|
| **search** | [**string**] | Search query | (optional) defaults to undefined|
| **sort** | [**string**] | Sorting column | (optional) defaults to undefined|
| **order** | [**&#39;asc&#39; | &#39;desc&#39;**]**Array<&#39;asc&#39; &#124; &#39;desc&#39;>** | Sorting order | (optional) defaults to 'asc'|
| **limit** | [**number**] | Paging limit | (optional) defaults to 100|
| **offset** | [**number**] | Paging offset | (optional) defaults to 0|


### Return type

**ListWorkspaceDocuments200Response**

### Authorization

[Header](../README.md#Header), [Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | A collection of documents |  -  |
|**403** | User is not authorized |  -  |
|**404** | Resource not found |  -  |
|**500** | Some internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **listWorkspaces**
> ListWorkspaces200Response listWorkspaces()


### Example

```typescript
import {
    WorkspaceApi,
    Configuration
} from 'gopadjs';

const configuration = new Configuration();
const apiInstance = new WorkspaceApi(configuration);

let search: string; //Search query (optional) (default to undefined)
let sort: string; //Sorting column (optional) (default to undefined)
let order: 'asc' | 'desc'; //Sorting order (optional) (default to 'asc')
let limit: number; //Paging limit (optional) (default to 100)
let offset: number; //Paging offset (optional) (default to 0)

const { status, data } = await apiInstance.listWorkspaces(
    search,
    sort,
    order,
    limit,
    offset
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **search** | [**string**] | Search query | (optional) defaults to undefined|
| **sort** | [**string**] | Sorting column | (optional) defaults to undefined|
| **order** | [**&#39;asc&#39; | &#39;desc&#39;**]**Array<&#39;asc&#39; &#124; &#39;desc&#39;>** | Sorting order | (optional) defaults to 'asc'|
| **limit** | [**number**] | Paging limit | (optional) defaults to 100|
| **offset** | [**number**] | Paging offset | (optional) defaults to 0|


### Return type

**ListWorkspaces200Response**

### Authorization

[Header](../README.md#Header), [Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | A collection of workspaces |  -  |
|**403** | User is not authorized |  -  |
|**500** | Some internal server error |  -  |
|**503** | The authorization backend could not decide, try again later |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **showWorkspace**
> Workspace showWorkspace()


### Example

```typescript
import {
    WorkspaceApi,
    Configuration
} from 'gopadjs';

const configuration = new Configuration();
const apiInstance = new WorkspaceApi(configuration);

let workspaceId: string; //A workspace identifier or slug (default to undefined)

const { status, data } = await apiInstance.showWorkspace(
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | A workspace identifier or slug | defaults to undefined|


### Return type

**Workspace**

### Authorization

[Header](../README.md#Header), [Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | The details for a workspace |  -  |
|**403** | User is not authorized |  -  |
|**404** | Resource not found |  -  |
|**500** | Some internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **showWorkspaceDocument**
> Document showWorkspaceDocument()


### Example

```typescript
import {
    WorkspaceApi,
    Configuration
} from 'gopadjs';

const configuration = new Configuration();
const apiInstance = new WorkspaceApi(configuration);

let workspaceId: string; //A workspace identifier or slug (default to undefined)
let documentId: string; //A document identifier or slug (default to undefined)

const { status, data } = await apiInstance.showWorkspaceDocument(
    workspaceId,
    documentId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | A workspace identifier or slug | defaults to undefined|
| **documentId** | [**string**] | A document identifier or slug | defaults to undefined|


### Return type

**Document**

### Authorization

[Header](../README.md#Header), [Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | The details for a document |  -  |
|**403** | User is not authorized |  -  |
|**404** | Resource not found |  -  |
|**500** | Some internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **updateWorkspace**
> Workspace updateWorkspace(createGroupRequest)


### Example

```typescript
import {
    WorkspaceApi,
    Configuration,
    CreateGroupRequest
} from 'gopadjs';

const configuration = new Configuration();
const apiInstance = new WorkspaceApi(configuration);

let workspaceId: string; //A workspace identifier or slug (default to undefined)
let createGroupRequest: CreateGroupRequest; //The workspace data to update

const { status, data } = await apiInstance.updateWorkspace(
    workspaceId,
    createGroupRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **createGroupRequest** | **CreateGroupRequest**| The workspace data to update | |
| **workspaceId** | [**string**] | A workspace identifier or slug | defaults to undefined|


### Return type

**Workspace**

### Authorization

[Header](../README.md#Header), [Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | The details for a workspace |  -  |
|**400** | Failed to parse request |  -  |
|**403** | User is not authorized |  -  |
|**404** | Resource not found |  -  |
|**422** | Failed to validate request |  -  |
|**500** | Some internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **updateWorkspaceDocument**
> Document updateWorkspaceDocument(createWorkspaceDocumentRequest)


### Example

```typescript
import {
    WorkspaceApi,
    Configuration,
    CreateWorkspaceDocumentRequest
} from 'gopadjs';

const configuration = new Configuration();
const apiInstance = new WorkspaceApi(configuration);

let workspaceId: string; //A workspace identifier or slug (default to undefined)
let documentId: string; //A document identifier or slug (default to undefined)
let createWorkspaceDocumentRequest: CreateWorkspaceDocumentRequest; //The document data to update

const { status, data } = await apiInstance.updateWorkspaceDocument(
    workspaceId,
    documentId,
    createWorkspaceDocumentRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **createWorkspaceDocumentRequest** | **CreateWorkspaceDocumentRequest**| The document data to update | |
| **workspaceId** | [**string**] | A workspace identifier or slug | defaults to undefined|
| **documentId** | [**string**] | A document identifier or slug | defaults to undefined|


### Return type

**Document**

### Authorization

[Header](../README.md#Header), [Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | The details for a document |  -  |
|**400** | Failed to parse request |  -  |
|**403** | User is not authorized |  -  |
|**404** | Resource not found |  -  |
|**422** | Failed to validate request |  -  |
|**500** | Some internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

