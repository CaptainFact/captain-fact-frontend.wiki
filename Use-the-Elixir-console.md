```elixir
# Dev images ship with a factory to quickly create users
# without worrying about invitations and emails
iex> DB.Factory.insert :user
%CaptainFact.Accounts.User{
  ...
  # Use generated email to connect. Password is "password"
  email: "tamara1970@gutmann.biz",
  ...
}

# You can also set properties directly, like:
iex> DB.Factory.insert :user, %{reputation: 5000, email: "jougier@captainfact.io"}

# You can do the same for most entities
iex> DB.Factory.insert :comment

# Remove all videos
iex> DB.Repo.delete_all(DB.Schema.Video)
```