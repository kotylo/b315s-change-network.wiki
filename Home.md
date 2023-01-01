# Application
You need .NET framework installed in order to run it.

## Configure
You should configure this application to use your router settings.
Open App.config file and edit it to match your config:
>     <appSettings>
>       <add key="login" value="admin"/>
>       <add key="password" value="password"/>
>       <add key="baseUrl" value="http://192.168.8.1"/>
>       <add key="monitorIntervalSeconds" value="30"/>
>       <add key="rebootAt" value="04:00"/>
>     </appSettings>

## Download
You can find executable files at the [Binaries](https://github.com/kotylo/b315s-change-network/tree/master/Binaries) folder.
Here is direct link:
* [**v1.1.1**] (https://github.com/kotylo/b315s-change-network/blob/master/Binaries/AlwaysLte-1.1.1.zip?raw=true) 2023-01-01
* [v1.1.0] (https://github.com/kotylo/b315s-change-network/blob/master/Binaries/AlwaysLte-1.1.0.zip?raw=true) 2016-04-07 
* [v1.0.0] (https://github.com/kotylo/b315s-change-network/blob/master/Binaries/AlwaysLte-1.0.0.zip?raw=true) 2016-02-13

### Changelog
> v1.1.1
* Fixed broken login (no need to do the RSA Encode now)
* Added daily rebooting option with `rebootAt` config

> v1.1.0
* Fixed issue when router is rebooted and checking stops
* Added better monitoring UI style.

> v1.0.0
*  Initial release

## Screenshot
![Screenshot](https://github.com/kotylo/b315s-change-network/blob/master/Binaries/always-lte.png)

# Privacy
No personal information is stored or passed anywhere with this app. It is simply created for convenience of having better Internet connection with this shitty router.