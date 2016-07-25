Welcome to the Openstack-Interface-on-GAPH-Protocol wiki!

# Introduction
Cloud computing is becoming a mainstream business tool and its attractiveness is increasing day-by-day however; it has its own challenges which we can overcome to some extent using the grid computing capabilities. We seek to benefit from both cloud computing and grid computing capabilities. OpenStack is a well known cloud computing software platform and HTCondor is a specialized workload management system for compute-intensive jobs and can be used to build Grid-style computing environments that cross administrative boundaries. In this project, our goal is to implement a simple and robust interface to manage OpenStack cluster on GAHP protocol along with HTCondor.





# DESIGN & IMPLEMENTATION
GAHP itself, as a protocol, is independent of the underlying transport protocol and requires only a reliable ordered bi-directional data stream channel however, it is assumed to read and respond to GAHP commands solely via stdin and stdout. GAHP server should not block a command in any circumstances when it is issued and all commands require a response nearly instantaneously. Therefore, most GAHP servers will be implemented as a multi-threaded process. 
### The following commands were implemented by our Openstack GAHP server:
KEYSTONE_SERVICE
NOVA_SERVER_CREATE
NOVA_SERVER_DELETE
NOVA_SERVER_LIST
NOVA_SERVER_LIST_DETAILS
These commands are specific to the Openstack GAHP. Most commands require a request to the Keystone service to authenticate, receive a token, and obtain the services catalog, followed by a request to the NovaCli or other service to perform the given command. A failure encountered during either request should be reported in the Result Line of the command. The request to the Keystone service can be performed once and the results are cached in memory if successful however, the failures may be cached for a short period of time. The same authentication token can be used for multiple requests to the NovaCli service.
The following is the Return Line for all Openstack GAHP commands unless otherwise specified.
    + Return Line:
<result> <CRLF>
        * result = the character "S" (no quotes) for the successful submission of the request (meaning the request is now pending), or an "E" (no quotes) for an error parsing the request or its arguments (e.g. an unrecognized or unsupported command, or missing or malformed arguments)
The following definitions are common to all GAHP protocol documents.
    <CRLF>
        The characters carriage return and line feed (in that order), _or_ solely the line feed character.
    <SP>
        The space character.
A. KEYSTONE_SERVICE
We need to set the identity attributes that are used for subsequent commands that involve contacting an Openstack service. This is the first command issued as it provides authentication and allows us to communicate with OpenStack. This is an immediate command that only updates internal state of the GAHP and all the commands received after this one should use the returned information from the keystone service such as token id. All other Openstack command will be successful only if they are issued after there is authenticated connection with the service and will return appropriate error message if any command is issued before this command is issued.
    + Request Line: 
KEYSTONE_SERVICE <SP> <url> <SP> <username> <SP> <password><SP> <tenant> <CRLF>
* url = URL of the Keystone service. Only a hostname or IP address is required; other portions the full URL should be filled with reasonable defaults.
        * username = username to be used when authenticating to the keystone service
        * password = password to be used when authenticating to the keystone sevice
        * tenant = tenant name to use in subsequent requests, or "NULL" (no quotes) to use the first tenant defined for the authenticated user
    + Result Line: None.