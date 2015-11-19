# Registration

## Registering Prekeys (first time)
This api registers your long-term identity key, your device, and the device's prekeys.

```
POST /api/v1/key/initial
Authorization: basic_auth

{
 <Prekeys protobuf structure>
}
```

1. basic_auth credentials are described [here](https://github.com/grdme/grd.me-server/wiki/API-Protocol#basic_auth)
1. `Prekeys protobuf structure` is protobuf structure that is defined [here](https://github.com/grdme/grd.me-server/wiki/Protobuf-Structures). The server expects the body to be of type `application/octet-stream`

##### Returns:

1. `200` request succeeded.
1. `401` invalid authentication credentials.
1. `415` badly formatted JSON.

## Update Prekeys (must already be registered)
This api adds the prequels included in the body to an already registered device

```
PUT /api/v1/key/update/
Authorization: basic_auth

{
 <Prekeys protobuf structure>
}
```

1. basic_auth credentials are described [here](https://github.com/grdme/grd.me-server/wiki/API-Protocol#basic_auth)
1. `Prekeys protobuf structure` is protobuf structure that is defined [here](https://github.com/grdme/grd.me-server/wiki/Protobuf-Structures). The server expects the body to be of type `application/octet-stream`

##### Returns:

1. `200` request succeeded.
1. `401` invalid authentication credentials.
1. `415` badly formatted JSON.



## Getting a contact intersection
### (not needed)
//come back. Needed for federated servers

At this point the client should be fully registered.

# Sending Messages
## Getting a recipient's PreKey

If a client does not have an existing session with a recipient, the client will need to retrieve a PreKey for the recipient in order to start one.

```
GET /api/v1/key/
Authorization: basic_auth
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
{
 <Prekeys protobuf structure> 
}
```

1. `Prekeys protobuf structure` is protobuf structure that is defined [here](https://github.com/grdme/grd.me-server/wiki/Protobuf-Structures).
    * In this response, the the `lastResortKey` field of the `Prekeys` protbuf will be null, and the `prequels` field will contain one perky for each device that belongs to the `identity_key`

## Submitting a message (needs revision)

```
POST /api/v1/message/
//Authorization (signature)

{
  
          messages: [{
                       headers: [
                                {
                                 recipient : "{identityKey|deviceId}", //string
                                 messageHeader: "{message_header}" //protobuf
                                },
                                ...
                               ]    
                       body: "{enc(enc(message))}", //protobuf
                     },
                     ...,
                    ]
}
```
1. `device_id_key`is the unique id of the device to which the message is being sent
1. `identity_key` is a Curve25519 public key with a leading byte of `0x05` to indicate its type that belongs to the user who's key you are fetching. This is a total of 33 bytes, base64 encoded without padding (no ==). Each client should have a single identity key generated at install time.
1. `type` is the type of message. Supported types are enumerated below.
1. `body` consists of the message which is encrypted with a symmetric algorithm, and then encrypted again with the pfs key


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

APN clients will receive a push notification:

```
{
  alert: "You have a new message!",
  "m": "{payload}"
}
```
GCM clients will receive a push notification:

```
{payload}
```
1. `payload` is a Base64 encoded (without padding) `IncomingPushMessageSignal`, which is encrypted and MAC'd using the `signalingKey` submitted during registration.
Encrypted IncomingPushMessageSignal format:

```
struct {
  opaque version[1];
  opaque iv[16];
  opaque ciphertext[...]; // The IncomingPushMessageSignal
  opaque mac[10];
}
```
The IncomingPushMessageSignal protocol buffer:
```
message IncomingPushMessageSignal {
  enum Type {
    UNKNOWN       = 0;
    CIPHERTEXT    = 1;
    KEY_EXCHANGE  = 2;
    PREKEY_BUNDLE = 3;
    PLAINTEXT     = 4;
  }
  optional Type   type         = 1;
  optional string source       = 2;
  optional uint32 sourceDevice = 7;
  optional string relay        = 3;
  optional uint64 timestamp    = 5;
  optional bytes  message      = 6; // Contains an encrypted PushMessageContent
}
```
# basic_auth