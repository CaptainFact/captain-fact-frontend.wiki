# General usage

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

# Remove all videos
iex> DB.Repo.delete_all(DB.Schema.Video)
```

# Moderation - Add flagged comments

```elixir
# Insert 5 comments with 10 flags on each
DB.Factory.insert_list(5, :comment) |> Enum.map(&DB.Factory.with_action/1) |> CaptainFact.TestUtils.flag_comments(10)
# Update flags
CaptainFact.Jobs.ModerationUpdater.update()
```


