# Registration

## Registering Prekeys (first time)

```
PUT /v1/key/initial
Authorization: initialAuth


{
  lastResortKey : {
                   keyId: 0xFFFFFF
                   publicKey: "{public_key}"
                   identityKey: "{identity_key}"
                   deviceIdKey : "{device_id_key}"
                  },
   prekeys: [
             {
              keyId: {key_id},
              publicKey: "{public_key}",
              identityKey: "{identity_key}"
              deviceIdKey : "{device_id_key}
             },
         ...]
}
```
//DB note: keep last resort & keys in separate places. look for keys first

1. `signature` is signature of the JSON object that composes the body of the request created using the clients elliptic curve long term private key.
1. `public_key` is a randomly generated Curve25519 public key with a leading byte of `0x05` to indicate its type. This is a total of 33 bytes, base64 encoded without padding (no ==).
1. `identity_key` (long term key) is a Curve25519 public key with a leading byte of `0x05` to indicate its type. This is a total of 33 bytes, base64 encoded without padding (no ==). Each client should have a single identity key generated at install time.
1. `key_id` each prekey has a unique 24bit identifier. The last resort key is always 0xFFFFFF.

##### Returns:

1. `200` request succeeded.
1. `401` invalid authentication credentials.
1. `415` badly formatted JSON.

## Update Prekeys (must already be registered)

```
PUT /v1/key/update/
Authorization: auth


{
  lastResortKey : {
                   keyId: 0xFFFFFF
                   publicKey: "{public_key}"
                   identityKey: "{identity_key}"
                   deviceIdKey : "{device_id_key}"
                  },
   prekeys: [
             {
              keyId: {key_id},
              publicKey: "{public_key}",
              identityKey: "{identity_key}"
              deviceIdKey : "{device_id_key}
             },
         ...]
}
```

1. `signature` is signature of the JSON object that composes the body of the request created using the clients elliptic curve long term private key.
1. `public_key` is a randomly generated Curve25519 public key with a leading byte of `0x05` to indicate its type. This is a total of 33 bytes, base64 encoded without padding (no ==).
1. `identity_key` (long term key) is a Curve25519 public key with a leading byte of `0x05` to indicate its type. This is a total of 33 bytes, base64 encoded without padding (no ==). Each client should have a single identity key generated at install time.
1. `key_id` each prekey has a unique 24bit identifier. The last resort key is always 0xFFFFFF.

##### Returns:

1. `200` request succeeded.
1. `401` invalid authentication credentials.
1. `415` badly formatted JSON.



## Getting a contact intersection
### (not needed)
//come back. Needed for federated servers

At this point the client should be fully registered.

# Sending Messages
## Message Format (needs revision)

Messages bodies sent and received by clients are a protocol buffer structure:

```
message PushMessageContent {
  message AttachmentPointer {
    optional fixed64 id          = 1;
    optional string  contentType = 2;
    optional bytes   key         = 3;
  }

  message GroupContext {
    enum Type {
      UNKNOWN = 0;
      UPDATE  = 1;
      DELIVER = 2;
      QUIT    = 3;
    }
    optional bytes             id      = 1;
    optional Type              type    = 2;
    optional string            name    = 3;
    repeated string            members = 4;
    optional AttachmentPointer avatar  = 5;
  }

  enum Flags {
    END_SESSION = 1;
  }

  optional string            body        = 1;
  repeated AttachmentPointer attachments = 2;
  optional GroupContext      group       = 3;
  optional Flags             flags       = 4;
}
```
## Getting a recipient's PreKey

If a client does not have an existing session with a recipient, the client will need to retrieve a PreKey for the recipient in order to start one.

```
GET /v1/keys/
//Authorization (signature)
{
    signature : "{signature}" //signed by identity key
    body : {
            identityKey : "{identity_key}",
           }
}
```
1. `identity_key` is a Curve25519 public key with a leading byte of `0x05` to indicate its type that belongs to the user who's key you are fetching. This is a total of 33 bytes, base64 encoded without padding (no ==). Each client should have a single identity key generated at install time.

##### Returns:

1. `401` invalid authentication credentials.
1. `413` rate limit exceeded.
1. `404` unknown/unregistered number.
1. `200` request succeeded. The structure below is returned.
```
{
  "prekeys" : [
    {
      "keyId": {key_id},
      "publicKey": "{public_key}",
      "identityKey": "{identity_key}",
      "deviceIdKey" : "{device_key}"    
    },
    ... //one perkey per device owned by <identityKey>
  ]
}
```
## Submitting a message (needs revision)

```
PUT /v1/messages/
//Authorization (signature)

{
  signature : "{signature}" //signed by identity key
  
  body : {
          messages: [{
                       headers: [
                                {
                                 deviceIdKey : "{device_id_key}", //different per recipient
                                 messageHeader: "{message_header}" //server doesn't care about contents
                                },
                                ...
                               ]    
                       body: "{enc(enc(message))}", //server doesn't care about contents //is a string
                     },
                     ...,
                    ]
         }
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