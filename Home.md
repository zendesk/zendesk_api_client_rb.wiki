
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