# Prekeys Protobuf
##### from /protobuf/keys.proto
```javascript
package protoprekeys;

// public/private keypair structure
message KeyPair {
    optional bytes public = 1;
    optional bytes private = 2;
}

// singular prekey structure containing keypairs
message Prekey {
    optional string deviceId = 1;
    optional int32 id = 2;
    optional KeyPair keyPair = 3;
}


//keys to be uploaded to server
message Prekeys {
    optional Prekey lastResortKey = 1;
    repeated Prekey prekeys = 2;
}
```
The `Prekeys` structure involves 3 nested structures (including itself). 

1. The first `KeyPair` structure is the foundation of the other two structures. It consists of:
    1. a `public` key of type `bytes`
    1. a `private` key of type `bytes`
    1. NOTE: both fields are optional, so it is not required to share both parts of a key, this is just the most flexible structure
1. The second `Prekey` structure represents a single prekey. It consists of:
    1. a `deviceId` field of type `string`
    1. an `id` field of type `int32`
    1. a `keyPair` field that is a `KeyPair` structure (described above)
1. The third `Prekeys` structure represents a list of prekeys that the client sends to the server. It consists of:
    1. a `lastResortKey` field that is  a `Prekey` structure (described above)
    2. a `prekeys` field that is an array of `Prekey` structures