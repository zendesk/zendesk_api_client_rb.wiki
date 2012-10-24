See:


* https://github.com/zendesk/zendesk_api_client_rb/issues/10
* https://github.com/zendesk/zendesk_api_client_rb/issues/14
* https://github.com/zendesk/zendesk_api_client_rb/issues/29
* https://github.com/zendesk/zendesk_api_client_rb/issues/54

```ruby
  query = client.users.search(:query => "test@example.com")
  client.search(query: 'type:ticket moon').first
```