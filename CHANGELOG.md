# Changelog

## Changes in version 2.0.0
- Upgraded target framework from `net5.0`/`net6.0` to `net10.0`
- Upgraded `EPiServer.CMS.UI.Core` from `[12.0.2, 13.0.0)` to `[13.0.0, 14.0.0)` (Optimizely CMS 13)
- Upgraded `EPiServer.Forms` from `5.0.1` to `6.0.0`
- Upgraded `MailChimp.Net.V3` from `5.5.0` to `5.8.2`
- Replaced removed `PostSubmissionActorBase.ActiveExternalFieldMappingTable` property with `IExternalFieldMappingService.GetActiveFieldMappingTable(FormIdentity)` (breaking API change in EPiServer.Forms 6.x)
- Replaced obsolete `[ScheduledPlugIn]` attribute with `[ScheduledJob]` on `MailChimpCacheScheduledJob`
- Updated `Program.cs` registration pattern (from `Startup.cs`-based `ConfigureServices` to minimal hosting model)

## Changes in version 1.0.0
- Released new nuget package: Optimizely Marketing Automation Connector for MailChimp