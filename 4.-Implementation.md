GAHP itself, as a protocol, is independent of the underlying transport protocol and requires only a reliable ordered bi-directional data stream channel however, it is assumed to read and respond to GAHP commands solely via stdin and stdout. GAHP server should not block a command in any circumstances when it is issued and all commands require a response nearly instantaneously. Therefore, most GAHP servers will be implemented as a multi-threaded process. 

The following commands were implemented by our Openstack GAHP server:
* KEYSTONE_SERVICE
* NOVA_SERVER_CREATE
* NOVA_SERVER_DELETE
* NOVA_SERVER_LIST
* NOVA_SERVER_LIST_DETAILS

These commands are specific to the Openstack GAHP. Most commands require a request to the Keystone service to authenticate, receive a token, and obtain the services catalog, followed by a request to the NovaCli or other service to perform the given command. A failure encountered during either request should be reported in the Result Line of the command. The request to the Keystone service can be performed once and the results are cached in memory if successful however, the failures may be cached for a short period of time. The same authentication token can be used for multiple requests to the NovaCli service.

The following is the Return Line for all Openstack GAHP commands unless otherwise specified:

`+ Return Line:`

`<result> <CRLF>`

        `* result = the character "S" (no quotes) for the successful submission of the request (meaning the request is now pending), or an "E" (no quotes) for an error parsing the request or its arguments (e.g. an unrecognized or unsupported command, or missing or malformed arguments)`

The following definitions are common to all GAHP protocol documents:

`<CRLF>`

        `The characters carriage return and line feed (in that order), _or_ solely the line feed character.`


   ` <SP>` `The space character.`