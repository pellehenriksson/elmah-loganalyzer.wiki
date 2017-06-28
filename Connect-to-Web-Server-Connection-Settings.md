## Description
If you like you can define web server connection settings in the config file of the application and then those settings will be available in the connect to web server dialog as shown below. Url is the only required parameter

```xml
<configSections>
    <section name="webserverConnections" type="ElmahLogAnalyzer.Core.Infrastructure.Configuration.WebServerConnectionsSection, ElmahLogAnalyzer.Core"/>
</configSections>

<webserverConnections>
    <connections>
        <add url="http://localhost:1234/elmah.axd" />
        <add url="http://production/someapp/elmah.axd" username="pelle" password="secret" domain="mydomain" />
    </connections>
</webserverConnections>
```