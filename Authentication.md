## Authentication

The following examples belong inside a a configuration block:
```ruby
  ZendeskAPI::Client.new do |config|
    # code goes here
  end
```

### Basic Password Authentication
```ruby
  config.username = "email@domain.com"
  config.password = "password"
```

### Token Authentication

```ruby
  config.username = "email@domain.com"
  # token found at Settings -> Channels -> API -> Token Access
  config.token = "kX53RIXZKUFhZxSYhRxe7QGFocTkDmmERDxpcddF"
  # these settings then create the following syntax:
  # curl -u email@domain.com/token:kX53RIXZKUFhZxSYhRxe7QGFocTkDmmERDxpcddF https://...
```

### OAuth

```ruby
  config.access_token = "kX53RIXZKUFhZxSYhRxe7QGFocTkDmmERDxpcddF"
```
