#### For the impatient
If the request matches no rule, the request is blocked (forbidden).
Making Elasticsearch REST API "read only" for the world, granting full access only to requests originating from localhost.
```
    - name: Full access to localhost
      type: allow
      hosts: [127.0.0.1]
    
    - name: Only accept GETs with empty body from the rest of the world
      type: allow
      methods: [GET]
      maxBodyLength: 0

```

Access control rules are specified as a YAML list in ```elasticsearch.yml``` under ```readonlyrest.access_control_rules``` YAML prefix.

```
# ... other ES configuration ...
readonlyrest:
    #... other ReadonlyRest plugin configuration..
    access_control_rules:
        # HERE LIVE THE RULES!
```

#####Generic layout of an access control rule
```
- name: <descriptive name of this rule, useful for debugging>
  type: <allow|forbid>
  hosts: <a list of (preferably numeric) IP addresses> # Optional
  uri_re: <a regular expression to match URI> # Optional
  methods: <a list of methods: GET,POST,...> # Optional
  maxBodyLength: <an integer representing the maximum size of the HTTP request body> # Optional
```
The simplest access control rule requires a name, a type and **at least one of the optional parameters**.

#### Configuration Example 
This is an example of how **readonlyrest** plugin full configuration would look like after the proposed change.
```
readonlyrest:
    # (De)activate plugin
    enable: true

    # HTTP response body in case of forbidden request. 
    # If this is null or omitted, the name of the first violated access control rule is returned (useful for debugging!)
    forbid_response_body: <h1>Forbidden</h1>
    
    # Default policy is to forbid everything, let's define a whitelist
    access_control_rules:
        # from these hosts, accept any method, any URI, any HTTP body
    - name: full access to internal servers
      type: allow 
      hosts: [127.0.0.1, 10.0.0.20, 10.0.2.112]

    # From any other hosts, check first they are not accessing private indexes 
    - name: forbid access to private index from external hosts
      type: forbid
      uri_re: .*reservedIdx.*
    
    # From external hosts, accept only GET and OPTION methods only if the HTTP requqest body is empty
    - name: restricted access to all other hosts
      type: allow
      methods: [OPTIONS,GET]
      maxBodyLength: 0
``` 
#### Test case 1: 
We receive a ```GET http://my.es.server/...reservedIdx?search...``` from IP address ```10.1.1.1```
* The first rule will not match, since origin address is not in the list
* The second rule will match because the URI matches the regular expression ```.*reservedIdx.*```

No need to check the third rule, since we already had a match. The matching rule was of type ```forbid```, therefore the request is rejected.

#### Test case 2: 
We receive a ```GET  http://my.es.server/...publicIdx?search...``` from IP address ```10.1.1.1``` with body length=0
* The first rule WILL NOT match, since origin address is not in the list
* The second rule WILL NOT match because the URI won't match the regular expression ```.*reservedIdx.*```
* The third rule WILL match, since body length is zero and method is GET

The request has matched the third rule, an ```allow``` rule, therefore we will accept the request.

#### Test case 3: 
We receive a ```POST http://my.es.server/...publicIdx?search``` from IP address ```10.1.1.1```.
None of the rules will match, that falls to the default policy which is ```forbid```.
