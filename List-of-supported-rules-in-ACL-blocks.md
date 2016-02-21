> The ACL is a list of rules grouped in blocks. Each block can `allow` or `forbid` 
> the requests that match ALL the rules in the block.

```yaml
 - name: a block to forbid access to private index
      type: forbid
      indices: [private-idx]
```

| Rule | Arguments (example) | Description |
| ---  | ---       | ---         |
| type | allow | **mandatory** if all the following rules match the request, then `allow` or `forbid` it|
| hosts | [localhost, 10.0.0.0/24] | a list of origin IP addresses or subnets|
| accept_x-forwarded-for_header | false | interpret the ```X-Forwarded-For``` header as origin host (useful for AWS ELB and other reverse proxies)| 
| methods | [GET, OPTIONS] | match the HTTP method|
| api_keys | [123456, abcdefg] |a list of api keys expected in the header ```X-Api-Key``` |
| uri_re | ^/secret-index/.* | a regular expression to match the request URI |
| maxBodyLength | 0 | limit HTTP request body length. |
| auth_key | sales:p455wd | HTTP Basic auth. Configure this value *in clear text*. Clients will need to provide the HTTP header e.g. ```Authorization: Basic c2FsZXM6cDQ1NXdk``` where "c2FsZXM6cDQ1NXdk" is base64 for "sales:p455wd". |
| indices | [sales, public] | Match the request if Elasticsearch is going to use either "sales" or "public" or both indices to execute the query|
