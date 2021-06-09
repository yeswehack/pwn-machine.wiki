# HTTP to HTTPS redirect

* First create a new `redirectScheme` middleware with `scheme` set to `https`.
![middleware](https://i.imgur.com/zdFhH4I.png)

* Then create a router using that middleware and the `noop@redis` service, don't forget to put a low priority on this router if you want to use http for some service later.
![router](https://i.imgur.com/iBfwxWd.png)


# DNS Rebinding

Create a LUA A rule that return a random IP from a list, don't forget to put a short TTL.

![rebind](https://i.imgur.com/UnM9V1T.png)


# Creating a catchall http

If you want to create a router that match all subdomain and a parent you can use this rule
```
HostRegexp(`example.com`, `{subdomain:.*}.example.com`)
```
And dont forget to put a low priority 

