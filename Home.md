***

# Search

See:

* https://github.com/zendesk/zendesk_api_client_rb/issues/10
* https://github.com/zendesk/zendesk_api_client_rb/issues/14
* https://github.com/zendesk/zendesk_api_client_rb/issues/29
* https://github.com/zendesk/zendesk_api_client_rb/issues/54

```ruby
  query = client.users.search(:query => "test@example.com")
  client.search(query: 'type:ticket moon').first

  client.tickets.find(id: '24')

```

# Caching

API calls are cached based upon their URI (including path and params)
See: https://github.com/zendesk/zendesk_api_client_rb/issues/54
