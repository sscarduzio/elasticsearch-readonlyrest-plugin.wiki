#### For the impatient: how to make ES "read only"

Install readonly-rest plugin, and append this to `conf/elasticsearch.yml`

```yml
readonlyrest:
    enable: true
    response_if_req_forbidden: Sorry, your request is forbidden.
    access_control_rules:

    - name: Accept all requests from localhost
      type: allow
      hosts: [127.0.0.1]
    
    - name: Accept only GETs with empty body from other host
      type: allow
      methods: [GET]
      maxBodyLength: 0
      indices: [catalogue] # index isolation

```

##### Keep in mind
1. This is a **whitelist**: if a request matches no rule, it's rejected.
2. For debug purposes, you can omit ```response_if_req_forbidden``` conf parameter, so the name of the violated rule will appear on the HTTP response.

**For finer control**: see also [the full list of supported rules](List-of-supported-rules-in-ACL-blocks)
