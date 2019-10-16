# Linq To SharePoint Framework.

## Usage
    using (var spContext = new SpDataContext("https://sp-site"))
    {
      spContext.Context.Credentials = new SharePointOnlineCredentials("user@domain", ConvertToSecureString("password"));
    }
### Or
    using (var clientContext = new ClientContext("https://sp-site"))
    {
      clientContext.Credentials = new SharePointOnlineCredentials("user@domain", ConvertToSecureString("password"));
      var spContext = new SpDataContext(clientContext);
    }

## [Create Model](https://github.com/rpohomenko/SharePoint/wiki/LinqToSp:-Create-Model)
## [Querying Data](https://github.com/rpohomenko/SharePoint/wiki/LinqToSp:-Querying-Data)
## [Saving Data](https://github.com/rpohomenko/SharePoint/wiki/LinqToSp:-Saving-Data)