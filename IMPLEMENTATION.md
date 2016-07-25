GAHP itself, as a protocol, is independent of the underlying transport protocol and requires only a reliable ordered bi-directional data stream channel however, it is assumed to read and respond to GAHP commands solely via stdin and stdout. GAHP server should not block a command in any circumstances when it is issued and all commands require a response nearly instantaneously. Therefore, most GAHP servers will be implemented as a multi-threaded process. 

The following commands were implemented by our Openstack GAHP server:
* KEYSTONE_SERVICE
* NOVA_SERVER_CREATE
* NOVA_SERVER_DELETE
* NOVA_SERVER_LIST
* NOVA_SERVER_LIST_DETAILS