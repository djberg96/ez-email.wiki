## Description

A very easy interface for sending simple text based emails.

## Installation

`gem install ez-email`

## Synopsis

```
require 'ez-email'
   
EZ::Email.deliver(
  :to      => 'your_friend@hotstuff.com',
  :from    => 'you@blah.com',
  :subject => 'Hello',
  :body    => 'How are you?'
)
```