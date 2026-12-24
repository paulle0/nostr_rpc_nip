# nostr_rpc_nip

This NIP defines a way to communicate over nostr relays in a rpc style format. 


## Events

There are two core event kinds:

- `Request event`: 14194
- `Response event`: 14195

### Request and response event

Both the request and response events SHOULD contain one p tag, containing the public key of the other party the request or response is sent to. 
The response event SHOULD contain an e tag with the id of the request event it is responding to. 

Example request:

```js
{
    "kind" 14194,
    "tags": [
        ["encryption", "nip44_v2"],
        ["p", "03..." ] // public key of the requestee
        // ...
    ],
    "content": nip44_encrypt({ // Encryption type corresponds to the `encryption` tag.
        "method": "...", // method, string
        "params": { // params, object
            "...": "..." // command-related data
        }
    }),
}
```

Example response:

```js
{
    "kind" 14195,
    "tags": [
        ["p", "03..." ] // public key of the requestor
        ["e", "1234..."] // id of the request event this is responding to
        // ...
    ],
    "content": nip44_encrypt({ // Encrypted using the scheme requested by the requestor.
        "result_type": "...", //indicates the structure of the result field
        "error": { //object, non-null in case of error
            "code": "...", //string error code, see below
            "message": "human readable error message"
        },
        "result": { // result, object. null in case of error.
            "...": "..." // command-related data
        }
    })
    // ...
}
```

The `result_type` field MUST contain the name of the method that this event is responding to.
The `error` field MUST contain a `message` field with a human readable error message and a `code` field with the error code if the command was not successful.
If the command was successful, the `error` field must be null.

The concrete values for the "method", "params", "result_type", "error", "result" - fields are defined in other NIPs that append this NIP.


## NRPC Bech32m

For display and adressing there should be a bech32m string-format for a NRPC (nostr rpc) pubkey-relay-combination (nrpc-node). 
The bech32m string should start with the format 'nrpc1...'. 
TLV 0 is the 32 bytes of the pubkey key of the nrpc-node. TLV 1 are the rende-vous(rv)-relays for the nrpc-node.
Nrpc-nodes can be referenced in events requiring an r with a tag format of ["r", "nrpc1..."].
