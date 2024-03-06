## How to make pre-release of fork

```PowerShell
# set version to use (avoid conflicting with upstream)
$version="3.6.0-pre"

# build with overriding the version
dotnet build -c Release /p:Version=${version}
dotnet pack -c Release /p:Version=${version}

dotnet nuget push .\CouchDB.Driver\bin\Release\CouchDB.NET.${version}.nupkg .\CouchDB.Driver.DependencyInjection\bin\Release\CouchDB.NET.DependencyInjection.${version}.nupkg --api-key $bagetApiKey --source https://baget.nefarius.at/v3/index.json
```