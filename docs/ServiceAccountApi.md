# ServiceAccountApi

All URIs are relative to *https://try.gopad.eu/api/v1*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**createServiceAccount**](#createserviceaccount) | **POST** /service-accounts | Create a service account|
|[**createServiceAccountToken**](#createserviceaccounttoken) | **POST** /service-accounts/{service_account_id}/tokens | Create an access token for a service account|
|[**deleteServiceAccount**](#deleteserviceaccount) | **DELETE** /service-accounts/{service_account_id} | Delete a service account and its tokens|
|[**deleteServiceAccountToken**](#deleteserviceaccounttoken) | **DELETE** /service-accounts/{service_account_id}/tokens/{token_id} | Revoke an access token of a service account|
|[**listServiceAccountTokens**](#listserviceaccounttokens) | **GET** /service-accounts/{service_account_id}/tokens | Fetch the access tokens of a service account|
|[**listServiceAccounts**](#listserviceaccounts) | **GET** /service-accounts | Fetch all service accounts|
|[**updateServiceAccount**](#updateserviceaccount) | **PUT** /service-accounts/{service_account_id} | Update a service account|

# **createServiceAccount**
> ServiceAccount createServiceAccount(createServiceAccountRequest)


### Example

```typescript
import {
    ServiceAccountApi,
    Configuration,
    CreateServiceAccountRequest
} from 'gopadjs';

const configuration = new Configuration();
const apiInstance = new ServiceAccountApi(configuration);

let createServiceAccountRequest: CreateServiceAccountRequest; //The service account to create

const { status, data } = await apiInstance.createServiceAccount(
    createServiceAccountRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **createServiceAccountRequest** | **CreateServiceAccountRequest**| The service account to create | |


### Return type

**ServiceAccount**

### Authorization

[Header](../README.md#Header), [Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | A service account |  -  |
|**403** | User is not authorized |  -  |
|**422** | Failed to validate request |  -  |
|**500** | Some internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **createServiceAccountToken**
> AccessTokenCreated createServiceAccountToken(createProfileTokenRequest)


### Example

```typescript
import {
    ServiceAccountApi,
    Configuration,
    CreateProfileTokenRequest
} from 'gopadjs';

const configuration = new Configuration();
const apiInstance = new ServiceAccountApi(configuration);

let serviceAccountId: string; //A service account identifier or username (default to undefined)
let createProfileTokenRequest: CreateProfileTokenRequest; //The access token to create

const { status, data } = await apiInstance.createServiceAccountToken(
    serviceAccountId,
    createProfileTokenRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **createProfileTokenRequest** | **CreateProfileTokenRequest**| The access token to create | |
| **serviceAccountId** | [**string**] | A service account identifier or username | defaults to undefined|


### Return type

**AccessTokenCreated**

### Authorization

[Header](../README.md#Header), [Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | A new access token, the secret is shown only here |  -  |
|**403** | User is not authorized |  -  |
|**404** | Resource not found |  -  |
|**422** | Failed to validate request |  -  |
|**500** | Some internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **deleteServiceAccount**
> Notification deleteServiceAccount()


### Example

```typescript
import {
    ServiceAccountApi,
    Configuration
} from 'gopadjs';

const configuration = new Configuration();
const apiInstance = new ServiceAccountApi(configuration);

let serviceAccountId: string; //A service account identifier or username (default to undefined)

const { status, data } = await apiInstance.deleteServiceAccount(
    serviceAccountId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **serviceAccountId** | [**string**] | A service account identifier or username | defaults to undefined|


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

# **deleteServiceAccountToken**
> Notification deleteServiceAccountToken()


### Example

```typescript
import {
    ServiceAccountApi,
    Configuration
} from 'gopadjs';

const configuration = new Configuration();
const apiInstance = new ServiceAccountApi(configuration);

let serviceAccountId: string; //A service account identifier or username (default to undefined)
let tokenId: string; //An access token identifier (default to undefined)

const { status, data } = await apiInstance.deleteServiceAccountToken(
    serviceAccountId,
    tokenId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **serviceAccountId** | [**string**] | A service account identifier or username | defaults to undefined|
| **tokenId** | [**string**] | An access token identifier | defaults to undefined|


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

# **listServiceAccountTokens**
> ListProfileTokens200Response listServiceAccountTokens()


### Example

```typescript
import {
    ServiceAccountApi,
    Configuration
} from 'gopadjs';

const configuration = new Configuration();
const apiInstance = new ServiceAccountApi(configuration);

let serviceAccountId: string; //A service account identifier or username (default to undefined)

const { status, data } = await apiInstance.listServiceAccountTokens(
    serviceAccountId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **serviceAccountId** | [**string**] | A service account identifier or username | defaults to undefined|


### Return type

**ListProfileTokens200Response**

### Authorization

[Header](../README.md#Header), [Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | A collection of access tokens |  -  |
|**403** | User is not authorized |  -  |
|**404** | Resource not found |  -  |
|**500** | Some internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **listServiceAccounts**
> ListServiceAccounts200Response listServiceAccounts()


### Example

```typescript
import {
    ServiceAccountApi,
    Configuration
} from 'gopadjs';

const configuration = new Configuration();
const apiInstance = new ServiceAccountApi(configuration);

let search: string; //Search query (optional) (default to undefined)
let sort: string; //Sorting column (optional) (default to undefined)
let order: 'asc' | 'desc'; //Sorting order (optional) (default to 'asc')
let limit: number; //Paging limit (optional) (default to 100)
let offset: number; //Paging offset (optional) (default to 0)

const { status, data } = await apiInstance.listServiceAccounts(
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

**ListServiceAccounts200Response**

### Authorization

[Header](../README.md#Header), [Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | A collection of service accounts |  -  |
|**403** | User is not authorized |  -  |
|**500** | Some internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **updateServiceAccount**
> ServiceAccount updateServiceAccount(updateServiceAccountRequest)


### Example

```typescript
import {
    ServiceAccountApi,
    Configuration,
    UpdateServiceAccountRequest
} from 'gopadjs';

const configuration = new Configuration();
const apiInstance = new ServiceAccountApi(configuration);

let serviceAccountId: string; //A service account identifier or username (default to undefined)
let updateServiceAccountRequest: UpdateServiceAccountRequest; //The service account to update

const { status, data } = await apiInstance.updateServiceAccount(
    serviceAccountId,
    updateServiceAccountRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **updateServiceAccountRequest** | **UpdateServiceAccountRequest**| The service account to update | |
| **serviceAccountId** | [**string**] | A service account identifier or username | defaults to undefined|


### Return type

**ServiceAccount**

### Authorization

[Header](../README.md#Header), [Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | A service account |  -  |
|**403** | User is not authorized |  -  |
|**404** | Resource not found |  -  |
|**422** | Failed to validate request |  -  |
|**500** | Some internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

