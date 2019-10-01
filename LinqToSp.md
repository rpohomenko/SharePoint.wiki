# Linq To SharePoint Framework.

## Usage
    var spContext = new SpDataContext("https://sp-site")
    spContext.Context.Credentials = new SharePointOnlineCredentials(
                                     "user@domain", ConvertToSecureString("password"));

## [Create Model](https://github.com/rpohomenko/SharePoint/wiki/LinqToSp:-Create-Model)
## [Querying Data](https://github.com/rpohomenko/SharePoint/wiki/LinqToSp:-Querying-Data)
## [Saving Data](https://github.com/rpohomenko/SharePoint/wiki/LinqToSp:-Saving-Data)