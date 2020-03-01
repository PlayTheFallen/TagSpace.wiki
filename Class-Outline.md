```cs
interface SpaceOptions {
  bool Private;
  bool Limited;
  DiscordUser[] Contributors;
}

interface SpaceModel : SpaceOptions {
  DiscordUser Author;
  Tag[] Tags;
  Date LastModified; // ?
  Date Created; // ?
}

interface TagOptions {
  
}

interface TagModel : TagOptions {
  
}

class Space {
  public Space(string name);

  public static Space Create(string, DiscordUser author, SpaceOptions options = {});
  public static bool Delete(string name);

  public Tag Random { get; }
  public void AddContributor(DiscordUser user);
  public void IsContributor(DiscordUser user);
  public void RemoveContributor(DiscordUser user);
  public vodi ClearContributors();
  
  public void AddContributors(DiscordUser[] users); // ?
  public void RemoveContributors(DiscordUser[] users); // ?
  
  // Query Methods
  public Tag GetTag(string tagName);
  public void TryGetTag(string tagName, out result);
  public bool HasTag(string tagName);

  // Input Methods
  public bool DeleteTag(string tagName);
  public bool Rename(string newName);
}

class Tag {
  public Tag() {}
}