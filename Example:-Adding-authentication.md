In this entry we'll explain how to use [warden](https://github.com/hassox/warden/) and [sequel_secure_password](https://github.com/mlen/sequel_secure_password) gems to add authentication to your app.

First of all, let's create an `User` model with an email and password:

### Migration

```ruby
# db/migrations/2_create_users.rb
Sequel.migration do
  change do
    create_table(:users) do
      primary_key :id

      column :email,           String,    null: false
      column :password_digest, String

      column :created_at,      DateTime,  null: false
      column :updated_at,      DateTime
    end
  end
end
```

We use the `password_digest` as it is the convention on `sequel_secure_password` for the column name, but that can be configured.

Run the migration: `bin/bs bundle exec rake db:migrate`.

### Model

With a simple validation for email presence:

```ruby
# models/user.rb
class User < Sequel::Model
  def validate
    super
    errors.add(:email, 'must be present') if !email || email.empty?
  end
end
```

### Adding Password check

Add `sequel_secure_password` to your `Gemfile` and run the usual bundling process.

As this is a model plugin, and should be available to all models, append `require 'secure_sequel_password'` to the `./models.rb` file header if you're not using Bundler.

Now you can simply use the Sequel convention for including plugins to a class, in this case for our `User` class:

```diff
diff --git a/models/user.rb b/models/user.rb
index ea8787d..8b8ce88 100644
--- a/models/user.rb
+++ b/models/user.rb
@@ -1,4 +1,6 @@
 class User < Sequel::Model
+  plugin :secure_password
+
   def validate
     super
     errors.add(:email, 'must be present') if !email || email.empty?
```

This `#plugin` call can accept configuration that is described on `sequel_secure_password` [README](https://github.com/mlen/sequel_secure_password). In particular we'll use the default one, which includes validations for the password presence and confirmation.

This is what's available for us now:

```ruby
user = User.new
user.password = "foo"
user.password_confirmation = "bar"
user.valid? # => false

user.password_confirmation = "foo"
user.valid? # => true

user.authenticate("foo") # => user
user.authenticate("bar") # => nil
```

Let's seed the database (and skip validations):

```ruby
User.new(email: 'elduderino@lebowski.com',
         password: 'youropinionman').
     save(validate: false)
```

It's done! Now we have implemented password validation logic into our `User` model, it was pretty straightforward and you can see what's happening under the hood [here](https://github.com/mlen/sequel_secure_password/blob/master/lib/sequel_secure_password.rb).

It's that simple.