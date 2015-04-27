Assuming you are already familiar with [Adding authentication](https://github.com/badosu/Yogurt/wiki/Example:-Adding-authentication) this guide will show how to store a remember me token.

## Setting up the Model

Let's create a `remember_me_token` field on the `users` table:

```ruby
# db/migrations/3_add_remember_me_token_to_users.rb

Sequel.migration do
  change do
    alter_table(:users) do
      add_column :remember_me_token, String

      add_index :remember_me_token
    end
  end
end
```

And create a method to regenerate the token for the user, when required:

```ruby
# models/user.rb
require 'securerandom'

#... class User < ...
  def remember_me!
    token = SecureRandom.urlsafe_base64

    until User.where(remember_me_token: token).empty? do
      token = SecureRandom.urlsafe_base64
    end

    update remember_me_token: token
  end
#...
```