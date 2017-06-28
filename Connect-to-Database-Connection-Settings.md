## Description

If you like you can define database connection settings in the config file of the application and then those settings will be available in the connect to database dialogs as shown below. Type and Name are the only required parameters. Valid values for type are `SqlServer` and `SqlServerCompact`

```xml
<configSections>
    <section name="databaseConnections" type="ElmahLogAnalyzer.Core.Infrastructure.Configuration.DatabaseConnectionsSection, ElmahLogAnalyzer.Core"/>
</configSections>

<databaseConnections>
    <connections>
        <add type="SqlServer" name="Development" server=".\sqlexpress" database="dev_db" username="user" password="password" />
        <add type="SqlServer" name="Production" server="SomeServer" database="prod_db" schema="customschema" username="user" password="password" application="/" />
        <add type="SqlServerCompact" name="SomeCompactDb" file="c:\somefile.sdf"  />
        <add type="SqlServerCompact" name="Another SomeCompactDb" file="c:\data\anotherfile.sdf"  />
    </connections>
</databaseConnections>
```