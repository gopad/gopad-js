# AuthApi

All URIs are relative to *https://try.gopad.eu/api/v1*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**showAuthConfig**](#showauthconfig) | **GET** /auth/config | Fetch how a client signs in at the identity provider|

# **showAuthConfig**
> AuthConfig showAuthConfig()

Public. Lists the OpenID Connect issuers a browser can sign in at and the public client id to use with the authorization code flow and PKCE. Gopad itself holds no sessions, the client sends the token it got from the issuer as bearer token.

### Example

```typescript
import {
    AuthApi,
    Configuration
} from 'gopadjs';

const configuration = new Configuration();
const apiInstance = new AuthApi(configuration);

const { status, data } = await apiInstance.showAuthConfig();
```

### Parameters
This endpoint does not have any parameters.


### Return type

**AuthConfig**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | How a client signs in at the identity provider |  -  |
|**500** | Some internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

