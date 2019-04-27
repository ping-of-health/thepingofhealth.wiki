This page will detail the API design for Ping of Health.

Do note that the design is not Final and bound for changes
API Base URL : pingofhealth/v1 

### Device
Everything about managing your home device 

| HTTP Method   | Path          | Description| API Security|
| ------------- |:-------------:| :-----:    | ----------:|
| POST    | /device | Add a new device entry| |
| GET    | /device/{deviceId}|  Get a device information based on database id   |     |
| GET    | /device/{uuid}|  Get a device information based on device's uuid.  |     |
| PUT    | /device/{deviceId}|  Update a device information based on database id   |     |
| DELETE    | /device/{deviceId}|  Update a device information based on database id   |     |
| POST    | /device/search|  Custom query string for complex search   |     |

### Account
Account Management
| HTTP Method   | Path          | Description| API Security|
| ------------- |:-------------:| :-----:    | ----------:|
| POST    | /account | Create new user account| |
| GET| /account/{accountId} | Get  user account| |
| PUT| /account/{accountId} | Update  user account| |

### Notification
App notification services based on events (TBC)

| HTTP Method   | Path          | Description| API Security|
| ------------- |:-------------:| :-----:    | ----------:|
| POST    | /notification| Create new subscription for this particular account| |
| PUT| /notification/{accountId}| Update subscription to notification for this particular account| |
| POST    | /notification/{accountId}/Publish| Publish notification to the user based on events| |