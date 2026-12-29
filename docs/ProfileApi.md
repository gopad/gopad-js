# ProfileApi

All URIs are relative to *https://try.gopad.eu/api/v1*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**createProfileToken**](#createprofiletoken) | **POST** /profile/tokens | Create an access token for the current user|
|[**deleteProfileToken**](#deleteprofiletoken) | **DELETE** /profile/tokens/{token_id} | Revoke an access token of the current user|
|[**listProfileTokens**](#listprofiletokens) | **GET** /profile/tokens | Fetch the access tokens of the current user|
|[**showProfile**](#showprofile) | **GET** /profile/self | Fetch profile details of the personal account|
|[**updateProfile**](#updateprofile) | **PUT** /profile/self | Update your own profile information|

# **createProfileToken**
> AccessTokenCreated createProfileToken(createProfileTokenRequest)


### Example

```typescript
import {
    ProfileApi,
    Configuration,
    CreateProfileTokenRequest
} from 'gopadjs';

const configuration = new Configuration();
const apiInstance = new ProfileApi(configuration);

let createProfileTokenRequest: CreateProfileTokenRequest; //The access token to create

const { status, data } = await apiInstance.createProfileToken(
    createProfileTokenRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **createProfileTokenRequest** | **CreateProfileTokenRequest**| The access token to create | |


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
|**422** | Failed to validate request |  -  |
|**500** | Some internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **deleteProfileToken**
> Notification deleteProfileToken()


### Example

```typescript
import {
    ProfileApi,
    Configuration
} from 'gopadjs';

const configuration = new Configuration();
const apiInstance = new ProfileApi(configuration);

let tokenId: string; //An access token identifier (default to undefined)

const { status, data } = await apiInstance.deleteProfileToken(
    tokenId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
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

# **listProfileTokens**
> ListProfileTokens200Response listProfileTokens()


### Example

```typescript
import {
    ProfileApi,
    Configuration
} from 'gopadjs';

const configuration = new Configuration();
const apiInstance = new ProfileApi(configuration);

const { status, data } = await apiInstance.listProfileTokens();
```

### Parameters
This endpoint does not have any parameters.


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
|**500** | Some internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **showProfile**
> Profile showProfile()


### Example

```typescript
import {
    ProfileApi,
    Configuration
} from 'gopadjs';

const configuration = new Configuration();
const apiInstance = new ProfileApi(configuration);

const { status, data } = await apiInstance.showProfile();
```

### Parameters
This endpoint does not have any parameters.


### Return type

**Profile**

### Authorization

[Header](../README.md#Header), [Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | The current profile details |  -  |
|**403** | User is not authorized |  -  |
|**500** | Some internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **updateProfile**
> Profile updateProfile(updateProfileRequest)


### Example

```typescript
import {
    ProfileApi,
    Configuration,
    UpdateProfileRequest
} from 'gopadjs';

const configuration = new Configuration();
const apiInstance = new ProfileApi(configuration);

let updateProfileRequest: UpdateProfileRequest; //The profile data to update

const { status, data } = await apiInstance.updateProfile(
    updateProfileRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **updateProfileRequest** | **UpdateProfileRequest**| The profile data to update | |


### Return type

**Profile**

### Authorization

[Header](../README.md#Header), [Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | The current profile details |  -  |
|**400** | Failed to parse request |  -  |
|**403** | User is not authorized |  -  |
|**422** | Failed to validate request |  -  |
|**500** | Some internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

