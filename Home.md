***


# Authentication

**password:**
```ruby
  config.username = "email@domain.com"
  config.password = "password"
```


**token:**
```ruby
  config.username = "email@domain.com/token"
  # token found at Settings -> Channels -> API -> Token Access
  config.password = "kX53RIXZKUFhZxSYhRxe7QGFocTkDmmERDxpcddF"
  # these settings then create the following syntax:
  # curl -u email@domain.com/token:kX53RIXZKUFhZxSYhRxe7QGFocTkDmmERDxpcddF https://...
```

# Search

See:

* https://github.com/zendesk/zendesk_api_client_rb/issues/10
* https://github.com/zendesk/zendesk_api_client_rb/issues/14
* https://github.com/zendesk/zendesk_api_client_rb/issues/29
* https://github.com/zendesk/zendesk_api_client_rb/issues/54

```ruby
  query = client.users.search(:query => "test@example.com")
  client.search(query: 'type:ticket moon').first

  client.tickets.find(id: '24').first

```

# Caching

API calls are cached based upon their URI (including path and params)
See: https://github.com/zendesk/zendesk_api_client_rb/issues/54