# Registration

## Registering Prekeys (first time)
This api registers your long-term identity key, your device, and the device's prekeys.

```
POST /api/v1/key/initial
Authorization: basic_auth

Body (application/octet-stream):
    <Prekeys protobuf structure>
```

1. basic_auth credentials are described [here](https://github.com/grdme/grd.me-server/wiki/API-Protocol#basic_auth)
1. `Prekeys protobuf structure` is protobuf structure that is defined [here](https://github.com/grdme/grd.me-server/wiki/Protobuf-Structures). The server expects the body to be of type `application/octet-stream`

##### Returns:

1. `200` request succeeded.
1. `401` invalid authentication credentials.
1. `415` badly formatted JSON.

## Update Prekeys (must already be registered)
This api adds the prekeys included in the body to an already registered device

```
PUT /api/v1/key/update/
Authorization: basic_auth

Body (application/octet-stream):
    <Prekeys protobuf structure>
```

1. basic_auth credentials are described [here](https://github.com/grdme/grd.me-server/wiki/API-Protocol#basic_auth)
1. `Prekeys protobuf structure` is protobuf structure that is defined [here](https://github.com/grdme/grd.me-server/wiki/Protobuf-Structures). The server expects the body to be of type `application/octet-stream`

##### Returns:

1. `200` request succeeded.
1. `401` invalid authentication credentials.
1. `415` badly formatted JSON.



## Adding device to identity key
##### Not implemented yet, but planned for future support of multi-device
```
POST /api/v1/key/addDevice
Authorization: basic_auth
````


# Sending Messages
## Getting a recipient's PreKey

If a client does not have an existing session with a recipient, the client will need to retrieve a PreKey for the recipient in order to start one.

```
GET /api/v1/key/
Authorization: basic_auth

Body (application/json):
{
    identityKey : "{identity_key}"
}
```
1. basic_auth credentials are described [here](https://github.com/grdme/grd.me-server/wiki/API-Protocol#basic_auth)
1. `identity_key` is a base64 encoded Curve25519 public key that belongs to the user who's key you are fetching. Each client should have a single identity key generated at install time.

##### Returns:

1. `401` invalid authentication credentials.
1. `413` rate limit exceeded.
1. `404` unknown/unregistered number.
1. `200` request succeeded. The structure below is returned.
```
 <Prekeys protobuf structure> 
```

1. `Prekeys protobuf structure` is protobuf structure that is defined [here](https://github.com/grdme/grd.me-server/wiki/Protobuf-Structures).
    * In this response, the the `lastResortKey` field of the `Prekeys` protbuf will be null, and the `prekeys` field will contain one prekey for each device that belongs to the `identity_key`

## Submitting a message

```
POST /api/v1/message/
Authorization: basic_auth

Body (application/json):
{
  messages: [{
               headers: [
                        {
                         recipient : "{identityKey|deviceId}", //string
                         messageHeader: "{message_header}" //protobuf
                        },
                        ...
                       ]    
               body: "body", //protobuf
             },
             ...,
            ]
}
```
1. The body consists of an array of messages
1. A message consists of an array of headers (one for each recipient of the message) and a body (one per message)
1. `identityKey|deviceId` is the concatenation of a recipient's base64 encoded long-term public key, the '|' character, and the deviceId of the device to which this message is being sent.
1. `message_header`is a protocol buffer that is unique to each recipient.
1. `body` is a protocol buffer containing the encrypted message.

##### Returns:

1. `401` invalid authentication credentials.
1. `409` mismatched devices.
1. `410` stale devices.
1. `413` rate limit exceeded.
1. `415` badly formatted JSON.
1. `200` request succeeded.

##### 409 Mismatched Devices:

This return code indicates that the devices in `messages` do not match the registered devices for `destination_number`. The response body indicates the mismatch:

```
{
  missingDevices: [{missing_device_id}, {another_missing_device_id}, ...],
  extraDevices: [{device_id_doesnt_exist}, ...]
}
```
##### 410 Stale Devices:

This return code indicates that a target device has re-installed and the requesting client is sending a message for a stale session. The response body indicates which devices are effected:

```
{
  staleDevices: [{stale_device_id}, ...]
}
```
##Receiving a message

# basic_auth
#####username
The username is of the form `base64(identityKey)|deviceId` where `base64(identityKey)` is your longterm public key base 64 encoded and deviceId is the device ID of the device you are making the request from.
#####password
The password is of the form `timestamp|signature(timestamp)`where `timestamp` is the current unix time and `signature(timestamp)` is a signature of the unix time from your longterm private key.