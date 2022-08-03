## Description

A very easy interface for sending simple text based emails.

## Installation

`gem install ez-email`

## Synopsis

```ruby
require 'ez-email'
   
EZ::Email.deliver(
  :to      => 'your_friend@hotstuff.com',
  :from    => 'you@blah.com',
  :subject => 'Hello',
  :body    => 'How are you?'
)
```

## Rationale
When I originally created this library many years ago the existing list of email handling libraries were either not designed for sending email, were extremely cumbersome, had lousy interfaces, or were no longer maintained.
   
I just wanted to send a flippin' email! This library scratched that itch at the time.

These days I would recommend the Pony library over this one. It's just about as simple and more flexible.

https://github.com/benprew/pony

## License

Apache-2.0