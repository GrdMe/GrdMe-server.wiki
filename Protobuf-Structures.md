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
    optional int32 id = 1;
    optional KeyPair keyPair = 2;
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
    **NOTE: both fields are optional, so it is not required to share both parts of a key, this is just the most flexible structure
1. The second `Prekey` structure represents a singular prekey. It consists of: