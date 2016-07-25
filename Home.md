Welcome to the Openstack-Interface-on-GAPH-Protocol wiki!

# Introduction
Cloud computing is becoming a mainstream business tool and its attractiveness is increasing day-by-day however; it has its own challenges which we can overcome to some extent using the grid computing capabilities. We seek to benefit from both cloud computing and grid computing capabilities. OpenStack is a well known cloud computing software platform and HTCondor is a specialized workload management system for compute-intensive jobs and can be used to build Grid-style computing environments that cross administrative boundaries. In this project, our goal is to implement a simple and robust interface to manage OpenStack cluster on GAHP protocol along with HTCondor.




# MOTIVATION
Although most grids and cloud services provide client libraries or modules in various languages that can be incorporated directly into applications that wish to use those services, there are several distinct advantages to using an independent GAHP server process instead. For instance, parts of the native API may provide only synchronous/blocking calls. Users who require a non-blocking/asynchronous interface must make use of multiple threads. Even if the native module is thread-safe, thread safety requires that all modules linked into the process be both re-entrant and in agreement upon a threading model. This may be a significant barrier when trying to integrate the service client module into legacy non-thread-safe code, or when attempting to link with commercial libraries which either have no support for threads or define their own threading model. But because the GAHP server runs as a separate process, it can be easily implemented as a multi-threaded server, and still present an asynchronous non-blocking protocol. Worse yet, there may not be a client module available in the language of the application wishing to use the service. With a GAHP server, langauage choice is immaterial.
GAHP facilitates the construction of multi-tier systems.  A first tier client can easily send ASCII commands via a socket (perhaps securely via an SSH or SSL tunnel) to a second tier running a GAHP server, allowing grid or cloud services to be consolidated at the second or third tier with minimal effort. Furthermore, GAHP, like many other simple ASCII-based protocols, supports the concept of component-based development independent of the software language used with minimal complexity. When a grid service has client modules available in multiple languages, those interfaces can look very different from each other. By using GAHP, a body of software could be written once with one interface and then subsequently utilize a GAHP server written in C, Java, or Perl and said GAHP server could be running locally or as a daemon on a remote host.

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