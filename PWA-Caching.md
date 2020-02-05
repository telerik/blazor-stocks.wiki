Disable caching on localhost by adding the Property ServiceWorkerIgnoreHosts to your .csproj
```
<PropertyGroup>
    <ServiceWorkerIgnoreHosts>'localhost','127.0.0.1','::1','MyPC'</ServiceWorkerIgnoreHosts>
</PropertyGroup>
```
The service worker will not register itself when the hostname matches anything in the list.
Note: the single quotes around each hostname are required for now - if you already ran it without this, just uninstall the service worker using browser dev tools - this will prevent

Set up your project so that the cache version is updated every build in development
```
    <VersionPrefix>0.1.0</VersionPrefix>
    <VersionSuffix>beta$([System.DateTime]::UtcNow.ToString("yyyyMMddhhmm"))</VersionSuffix>
    <Version>$(VersionPrefix)-$(VersionSuffix)</Version>
    <ServiceWorkerCacheName>blazored-gitter</ServiceWorkerCacheName>
    <ServiceWorkerCacheVersion>$(Version)$([System.DateTime]::UtcNow.ToString("ss"))</ServiceWorkerCacheVersion>
    <ServiceWorkerCacheVersion Condition="'$(Configuration)' == 'Release'">$(Version)</ServiceWorkerCacheVersion>
    <ServiceWorkerForce>true</ServiceWorkerForce>
```