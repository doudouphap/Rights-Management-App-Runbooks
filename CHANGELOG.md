# Changelog

All notable changes to this project are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- **`Create-EntraAUGroupMember`**, migrated from 1.0. It adds the group in the payload to
  the administrative unit by the two object ids it looked up, completes the job if the
  group is already a member, refuses a unit with dynamic membership, and retries a unit or
  group Graph does not know yet (D18). Nothing is written back: ServiceNow's administrative
  unit member table holds users only, and 1.0's write-back looked the group up as a user
  and wrote nothing. 1.0 also connected with a credential name fixed in the code. No
  module change.
- **`Create-EntraGroupMember`**, migrated from 1.0. It adds the user in the payload to the
  group by the two object ids it looked up, completes the job if the user is already a
  member, refuses a group with dynamic membership, and retries a group or user Graph does
  not know yet (D18). It then records the membership through
  `PUT /domain/{DomainId}/entraidgroupmember/insertMultiple`. 1.0 always ran its failure
  callback after a successful addition, which set the ServiceNow record Failed. No module
  change.
- **`Import-ADGroups`**, **`Import-ADGroupMembers`**, **`Import-ADManagers`** and
  **`Import-ADOrganizationalUnits`**, migrated from 1.0. No module change.
  - `Import-ADGroups` imports the groups changed in the last `ChangedWithinHours` (24)
    hours (`whenChanged`, so changed memberships come too; 1.0 took only new groups) and
    the members of synced groups, with each synced group's member cleanup. It calls no
    group cleanup; 1.0 called `/adgroup/cleanup`, then the Entra ID group cleanup.
  - `Import-ADGroupMembers` reads one group's members with one `(memberOf=<DN>)` search,
    without the 5,000-member limit and without one lookup per member, writes them to
    `/adgroupmember/insertMultiple` and then calls `/adgroupmember/cleanup` for the group.
    1.0 swallowed every failed member and called the Entra ID group cleanup.
  - `Import-ADManagers` writes every user's manager DN to `/aduser/insertMultiple` in
    update mode; an empty manager clears it. 1.0 looked every manager up separately,
    never cleared a removed one, and called `/user/cleanup`.
  - `Import-ADOrganizationalUnits` is now a full import of every OU with
    `/adorganizationalunit/cleanup` afterwards. 1.0 took only the OUs created since the
    previous day and had no initial OU import, so existing OUs never reached ServiceNow.
  Update mode in `/aduser/insertMultiple` and the `adorganizationalunit` endpoints are
  still to be built on the ServiceNow side (D14).
- **`Import-EntraAdministrativeUnit`**, migrated from 1.0. It reads every administrative
  unit a Graph page of `ImportBatchSize` (200) at a time and writes each page to
  `PUT /domain/{DomainId}/entraidadministrativeunit/insertMultiple`, which upserts on
  `id`. When every unit was written it sends `started_at` to
  `PATCH /domain/{DomainId}/entraidadministrativeunit/cleanup`, which marks the units
  deleted in Entra ID as Obsolete. 1.0 read only the first 100 units and never marked a
  deleted one. Members are not imported, as in 1.0. Both endpoints are still to be built
  on the ServiceNow side (D14). No module change.
- **`Import-EntraManagers`** and **`Import-EntraGuestSponsors`**, migrated from 1.0. They
  read every user (every guest, for sponsors) a Graph page at a time and write only
  `objectguid` and `manager` (or `sponsor`) to
  `PUT /domain/{DomainId}/entraiduser/insertMultiple` with `"mode": "update"`, so a user
  ServiceNow does not have is skipped instead of created. A user without a manager or
  sponsor is sent an empty string, which clears the field. 1.0 never cleared a removed
  manager or sponsor, read only the first 100 guests, and called `/user/cleanup`, 1.0's
  cleanup of Active Directory users, after both. Update mode is still to be added to the
  endpoint on the ServiceNow side. No module change.
- **`Initial-Import-ADGroups`**, migrated from 1.0. It reads every AD group first, then
  writes them in batches of `ImportBatchSize` (200) to
  `PUT /domain/{DomainId}/adgroup/insertMultiple`; for each group with a `sync_policy`
  above 0 it writes every direct member to `/adgroupmember/insertMultiple`, followed by
  `/adgroupmember/cleanup` for that group, and when every record was written it sends
  `started_at` to `PATCH /domain/{DomainId}/adgroup/cleanup`. In 1.0 the member import
  was commented out as not working, and it called 1.0's `/adgroup/cleanup`, which then
  meant Entra ID, so AD groups were never cleaned up. The manager is sent as `managedby`,
  which the endpoint resolves; 1.0 sent it in a reference field, where it was never set.
  The four endpoints are still to be built on the ServiceNow side (D14). No module change.
- **`Initial-Import-EntraGroups`**, migrated from 1.0. It imports every Entra ID group a
  Graph page of `ImportBatchSize` (200) at a time through
  `PUT /domain/{DomainId}/entraidgroup/insertMultiple`, and for each group with a
  `sync_policy` above 0 every member through `/entraidgroupmember/insertMultiple`,
  followed by `/entraidgroupmember/cleanup` for that group. When every record was written
  it sends `started_at` to `PATCH /domain/{DomainId}/entraidgroup/cleanup`, which marks
  the groups deleted in Entra ID as Obsolete. In 1.0 the member import was commented out
  as not working. `source` ('Cloud' or 'Windows Server AD') is sent as 1.0 did, and
  `Import-EntraGroups` now sends it too. `/entraidgroup/cleanup` is still to be built on
  the ServiceNow side (D14). No module change.
- **`Import-EntraGroupMembers`**, migrated from 1.0. For the group in the payload field
  `group` it writes every direct member, a page of `ImportBatchSize` (200) at a time, to
  `PUT /domain/{DomainId}/entraidgroupmember/insertMultiple`, then sends the group and
  `started_at` to `PATCH /domain/{DomainId}/entraidgroupmember/cleanup`, which marks as
  Obsolete the group's members that left it; only when every member was written. A group
  not found completes the job if it is in deleted items, and is retried otherwise (D19).
  1.0 swallowed every failed member, called `/adgroup/cleanup`, the cleanup of every Entra
  ID group, after one group's members, and never marked a member who had left. 1.0's
  `Get-EntraGroupMembers` was the same file and is replaced by this one. Both endpoints
  are still to be built on the ServiceNow side (D14). No module change.
- **`Import-EntraGroups`**, migrated from 1.0. It imports the Entra ID groups created in
  the last `CreatedWithinHours` (24) hours, asking Graph for only those with an advanced
  query instead of reading every group, and writes them a page of `ImportBatchSize` (200)
  at a time to `PUT /domain/{DomainId}/entraidgroup/insertMultiple`. For each group the
  endpoint answers with a `sync_policy` above 0 it writes every direct member, every page
  of them, to `/entraidgroupmember/insertMultiple`; 1.0 read only the first 100. It calls
  no cleanup: 1.0 called `/adgroup/cleanup` after writing only the new groups. Both
  endpoints are still to be built on the ServiceNow side (D14). No module change.
- **`Import-ADUsers`**, migrated from 1.0. 1.0 filtered on `whenCreated` without
  requesting it, so it never imported a user, and called the AD user cleanup afterwards,
  which would have removed every older user. It reads the users whose `whenChanged`
  is within the last `ChangedWithinHours` (24) hours from the domain controller, so new
  and changed users both come, and writes them in batches of `ImportBatchSize` (200) to
  `PUT /domain/{DomainId}/aduser/insertMultiple` with the fields `Initial-Import-ADUsers`
  sends. It calls no cleanup, which belongs to the weekly full import. No module change.
- **The full user imports now clean up after themselves.** `Initial-Import-ADUsers` and
  `Initial-Import-EntraUsers` send `started_at`, when the import began, to
  `PATCH /domain/{DomainId}/aduser/cleanup` and `/entraiduser/cleanup`, which mark as
  Obsolete the users that import did not write. They are meant to run weekly, so users
  changed or deleted in the directory are found. No module change
  ([#185](https://github.com/Mjolner-ServiceNow/Rights-Management-App-Runbooks/issues/185),
  [#193](https://github.com/Mjolner-ServiceNow/Rights-Management-App-Runbooks/issues/193)).
- **`Import-EntraMFA`**, migrated from 1.0. It writes each Entra ID user's SMS phone
  number, the number of their mobile authentication method, to `mfasms` through
  `PUT /domain/{DomainId}/entraiduser/insertMultiple`, sending only `objectguid` and
  `mfasms`, which the endpoint upserts while keeping every other field. A user without a
  mobile method gets an empty string, which clears the field. Without `Id` in the
  payload it imports every user in the tenant, a Graph page of `ImportBatchSize` (200)
  users and one request at a time, renewing the Graph connection between pages; with
  `Id` it imports that one user, as 1.0 did. 1.0 sent the whole user again to the
  endpoint that now means Active Directory, sent every phone number the user had, and
  called cleanup and flipped the domain's sync state for every single user; 2.0 does
  neither. A 429 that outlasts the Graph SDK's own retries is run again by the loop
  ([#69](https://github.com/Mjolner-ServiceNow/Rights-Management-App-Runbooks/issues/69)).
- **`Initial-Import-EntraUsers`**, migrated from 1.0 and rebuilt as `docs/DECISIONS.md` D12
  agreed. It reads the tenant's users from Graph a page of `ImportBatchSize` (200) at a
  time, renewing the Graph connection between pages, and writes each page to
  `PUT /domain/{DomainId}/entraiduser/insertMultiple`, which upserts on `objectguid`, the
  Graph object id. 1.0 wrote one `PUT` per user to `/aduser`, which is now Active
  Directory's (D14). A user the endpoint does not report as inserted or updated fails the
  job. The domain's sync state is `updating` while the import runs and `ready` afterwards,
  also after a failure; 1.0 never set it back. The MFA phone is no longer read or sent
  (Import-EntraMFA owns it), `employeehiredate` is ServiceNow Date/Time in UTC, the office
  phone goes to `office_phone` and the office location to `officelocation`, and every
  empty value is sent as an empty string. No cleanup is called: `/entraiduser/cleanup`
  does not exist yet
  ([#192](https://github.com/Mjolner-ServiceNow/Rights-Management-App-Runbooks/issues/192),
  [#193](https://github.com/Mjolner-ServiceNow/Rights-Management-App-Runbooks/issues/193)),
  so a user deleted from Entra ID stays in ServiceNow
  ([#75](https://github.com/Mjolner-ServiceNow/Rights-Management-App-Runbooks/issues/75)).
- **`Import-EntraUsers`**, migrated from 1.0. It is the hourly command the ServiceNow
  application already sends, and imports, as 1.0 did, the Entra ID users created in the
  last `CreatedWithinHours` (24) hours. They are read from Graph a page at a time and
  written in batches of `ImportBatchSize` (200) to
  `PUT /domain/{DomainId}/entraiduser/insertMultiple`, which upserts on `objectguid`, the
  Graph object id, instead of one `PUT` per user to `/aduser`, which is now Active
  Directory's (D14). It calls no cleanup: 1.0 called `/aduser/cleanup` after writing only
  the new users, which would delete every older one, and `/entraiduser/cleanup` does not
  exist yet. The MFA phone is no longer read or sent, since `Import-EntraMFA` owns it, and
  a field left out keeps its value. `mobile` is now the user's mobile phone, which 1.0
  never filled; `employeetype`, `preferredlanguage` and `office_phone` are added. Every
  empty value is sent as an empty string, so a value cleared in Entra ID is cleared in
  ServiceNow. The domain's sync state goes back to `ready` also after a failure
  ([#71](https://github.com/Mjolner-ServiceNow/Rights-Management-App-Runbooks/issues/71)).
- **`Initial-Import-ADUsers` sends the display name as `name`.** The ServiceNow AD user
  table has no `displayname` field, so the display name was dropped. The ServiceNow team
  decided it belongs in `name`. A user without a display name, such as a built-in
  account, gets AD's `Name` (the CN), as before. `displayname` is no longer sent
  ([#188](https://github.com/Mjolner-ServiceNow/Rights-Management-App-Runbooks/issues/188)).
- **`Initial-Import-ADUsers` sends `extensionAttribute1` to `15`** as
  `extensionattribute1` to `15`, which the ServiceNow AD user table already has and
  neither 1.0 nor #73 filled. The attributes exist only in a forest whose schema was
  extended for Exchange, and asking `Get-ADUser` for one the schema lacks fails the whole
  read, so the runbook reads the schema first and asks only for those it has. Every
  value that is empty in AD, of any field, is now sent as an empty string instead of null:
  `/aduser/insertMultiple` clears a field given an empty string but keeps it given null,
  so a title, an expiry date or an extension attribute cleared in AD stayed in ServiceNow
  ([#186](https://github.com/Mjolner-ServiceNow/Rights-Management-App-Runbooks/issues/186)).
- **`Initial-Import-ADUsers`**, migrated from 1.0 and rebuilt as `docs/DECISIONS.md` D12
  agreed. It writes the users in batches of `ImportBatchSize` (200) to
  `PUT /domain/{DomainId}/aduser/insertMultiple`, which upserts on `objectguid`, instead of
  one `PUT` per user. A user the endpoint does not report as inserted or updated fails the
  job, and `/aduser/cleanup` then is not called, so a partial import cannot delete good
  records. The domain's sync state is `updating` while the import runs and `ready`
  afterwards, also after a failure; 1.0 set it to `ready` before the import started. Dates
  are sent as ServiceNow Date/Time and `lastLogon` is converted from FILETIME; 1.0 sent
  ISO 8601, stored as midnight, and the raw number, stored as a date in the year 9260. The
  directory is read in full before anything is written, so the Active Directory Web
  Services enumeration is not held open for the length of the import
  ([#73](https://github.com/Mjolner-ServiceNow/Rights-Management-App-Runbooks/issues/73)).

## [2.6.0] - 2026-10-15

### Changed
- docs: bring HANDOVER's state of the work up to 2.5.0 by @daoradmin in https://github.com/Mjolner-ServiceNow/Rights-Management-App-Runbooks/pull/177
- docs: say how to clean up a test administrative unit by @daoradmin in https://github.com/Mjolner-ServiceNow/Rights-Management-App-Runbooks/pull/178
- docs: say that main now requires green CI by @daoradmin in https://github.com/Mjolner-ServiceNow/Rights-Management-App-Runbooks/pull/179
- feat: migrate Update-EntraUserHideMailbox, hiding through Exchange by @daoradmin in https://github.com/Mjolner-ServiceNow/Rights-Management-App-Runbooks/pull/181

## [2.5.0] - 2026-10-15

### Changed
- feat: migrate Unlock-ADUser, the reference Active Directory runbook by @daoradmin in https://github.com/Mjolner-ServiceNow/Rights-Management-App-Runbooks/pull/122
- docs: delegate the AD service account's rights, and say which runbook needs which by @daoradmin in https://github.com/Mjolner-ServiceNow/Rights-Management-App-Runbooks/pull/125
- feat: migrate Enable-ADUser by @daoradmin in https://github.com/Mjolner-ServiceNow/Rights-Management-App-Runbooks/pull/126
- feat: migrate Disable-ADUser by @daoradmin in https://github.com/Mjolner-ServiceNow/Rights-Management-App-Runbooks/pull/127
- feat: migrate Remove-ADUser by @daoradmin in https://github.com/Mjolner-ServiceNow/Rights-Management-App-Runbooks/pull/128
- feat: migrate Set-ADUserPassword by @daoradmin in https://github.com/Mjolner-ServiceNow/Rights-Management-App-Runbooks/pull/129
- fix: grant Delete on the delegated objects, not only Delete Child on their OU by @daoradmin in https://github.com/Mjolner-ServiceNow/Rights-Management-App-Runbooks/pull/132
- feat: migrate Remove-ADGroup by @daoradmin in https://github.com/Mjolner-ServiceNow/Rights-Management-App-Runbooks/pull/133
- feat: migrate Remove-ADGroupMember by @daoradmin in https://github.com/Mjolner-ServiceNow/Rights-Management-App-Runbooks/pull/134
- feat: migrate Move-ADGroupToOrganizationalUnit by @daoradmin in https://github.com/Mjolner-ServiceNow/Rights-Management-App-Runbooks/pull/135
- feat: migrate Remove-ADOrganizationalUnit by @daoradmin in https://github.com/Mjolner-ServiceNow/Rights-Management-App-Runbooks/pull/136
- docs: write the runbook migration procedure down as the migrate-runbook skill by @daoradmin in https://github.com/Mjolner-ServiceNow/Rights-Management-App-Runbooks/pull/138
- feat: migrate Disable-RevokeSignInTokens by @daoradmin in https://github.com/Mjolner-ServiceNow/Rights-Management-App-Runbooks/pull/139
- feat: migrate Disable-EntraUser by @daoradmin in https://github.com/Mjolner-ServiceNow/Rights-Management-App-Runbooks/pull/140
- feat: migrate Remove-EntraUser by @daoradmin in https://github.com/Mjolner-ServiceNow/Rights-Management-App-Runbooks/pull/142
- feat: migrate Enable-EntraUser by @daoradmin in https://github.com/Mjolner-ServiceNow/Rights-Management-App-Runbooks/pull/143
- feat: migrate Remove-EntraGroup by @daoradmin in https://github.com/Mjolner-ServiceNow/Rights-Management-App-Runbooks/pull/145
- feat: migrate Set-EntraUserAuthenticationPhoneMethod by @daoradmin in https://github.com/Mjolner-ServiceNow/Rights-Management-App-Runbooks/pull/148
- feat: migrate Set-EntraUserPassword by @daoradmin in https://github.com/Mjolner-ServiceNow/Rights-Management-App-Runbooks/pull/149
- feat: migrate Remove-EntraGroupMember by @daoradmin in https://github.com/Mjolner-ServiceNow/Rights-Management-App-Runbooks/pull/150
- feat: migrate Create-EntraAUUserMember by @daoradmin in https://github.com/Mjolner-ServiceNow/Rights-Management-App-Runbooks/pull/151
- feat: migrate Remove-EntraAdministrativeUnit by @daoradmin in https://github.com/Mjolner-ServiceNow/Rights-Management-App-Runbooks/pull/152
- feat: migrate Remove-EntraAUUserMember by @daoradmin in https://github.com/Mjolner-ServiceNow/Rights-Management-App-Runbooks/pull/153
- feat: migrate Remove-EntraAUGroupMember by @daoradmin in https://github.com/Mjolner-ServiceNow/Rights-Management-App-Runbooks/pull/154
- fix: read Create-EntraUser's payload fields without StrictMode errors by @daoradmin in https://github.com/Mjolner-ServiceNow/Rights-Management-App-Runbooks/pull/158
- fix: refuse a dynamic administrative unit in Remove-EntraAUGroupMember by @daoradmin in https://github.com/Mjolner-ServiceNow/Rights-Management-App-Runbooks/pull/160
- docs: record that Entra ID runbooks refuse objects synced from AD (D16) by @daoradmin in https://github.com/Mjolner-ServiceNow/Rights-Management-App-Runbooks/pull/162
- fix: revoke a synced user's sessions before failing Revoke-SignInTokens by @daoradmin in https://github.com/Mjolner-ServiceNow/Rights-Management-App-Runbooks/pull/163
- fix: fail Create-EntraUser with Graph's reason when the create is refused by @daoradmin in https://github.com/Mjolner-ServiceNow/Rights-Management-App-Runbooks/pull/164
- fix: let Create-EntraUser's existence check fail on Graph errors by @daoradmin in https://github.com/Mjolner-ServiceNow/Rights-Management-App-Runbooks/pull/165
- fix: give Create-EntraUser's own message when there is no default domain by @daoradmin in https://github.com/Mjolner-ServiceNow/Rights-Management-App-Runbooks/pull/166
- fix: return failed rows' records from Start-RmaTestJob by @daoradmin in https://github.com/Mjolner-ServiceNow/Rights-Management-App-Runbooks/pull/167
- fix: name the queue command on every log record of a run by @daoradmin in https://github.com/Mjolner-ServiceNow/Rights-Management-App-Runbooks/pull/168
- fix: fail a request at once when Retry-After asks for too long by @daoradmin in https://github.com/Mjolner-ServiceNow/Rights-Management-App-Runbooks/pull/169
- docs: record the provisioning route and hosts from a real run by @daoradmin in https://github.com/Mjolner-ServiceNow/Rights-Management-App-Runbooks/pull/171
- docs: point HANDOVER at where the internal material is kept by @daoradmin in https://github.com/Mjolner-ServiceNow/Rights-Management-App-Runbooks/pull/172
- feat: let a runbook body ask for a job to be run again shortly by @daoradmin in https://github.com/Mjolner-ServiceNow/Rights-Management-App-Runbooks/pull/174
- fix: retry Entra objects Graph has not replicated yet before giving up by @daoradmin in https://github.com/Mjolner-ServiceNow/Rights-Management-App-Runbooks/pull/175

## [2.2.0] - 2026-10-12

### Changed
- fix: renew Graph and Exchange sessions before their tokens expire by @daoradmin in https://github.com/Mjolner-ServiceNow/Rights-Management-App-Runbooks/pull/120

## [2.1.2] - 2026-10-12

### Changed
- fix: catch $ParameterObject and whole payloads passed to Write-RmaLog by @daoradmin in https://github.com/Mjolner-ServiceNow/Rights-Management-App-Runbooks/pull/118
- fix: redact secret-like names by pattern and secrets inside log text by @daoradmin in https://github.com/Mjolner-ServiceNow/Rights-Management-App-Runbooks/pull/119

## [2.1.1] - 2026-10-12

### Changed
- feat: run a working-tree runbook on a test Hybrid Worker without a push by @daoradmin in https://github.com/Mjolner-ServiceNow/Rights-Management-App-Runbooks/pull/19
- docs: teach agents to test on a Hybrid Worker, and what Bastion needs by @daoradmin in https://github.com/Mjolner-ServiceNow/Rights-Management-App-Runbooks/pull/20
- Renew a running job's claim, and give each execution its own worker id by @daoradmin in https://github.com/Mjolner-ServiceNow/Rights-Management-App-Runbooks/pull/21
- Stop the watchdog calling a private module function by @daoradmin in https://github.com/Mjolner-ServiceNow/Rights-Management-App-Runbooks/pull/22
- feat: send the health check result to ServiceNow by @daoradmin in https://github.com/Mjolner-ServiceNow/Rights-Management-App-Runbooks/pull/25
- docs: check the documentation against the code before a handover by @daoradmin in https://github.com/Mjolner-ServiceNow/Rights-Management-App-Runbooks/pull/26
- docs: point the handover at the RMA 2.0 project board by @daoradmin in https://github.com/Mjolner-ServiceNow/Rights-Management-App-Runbooks/pull/37
- docs: track all work as an issue with an owner, on the project board by @daoradmin in https://github.com/Mjolner-ServiceNow/Rights-Management-App-Runbooks/pull/39
- docs: record the naming standard for the ServiceNow REST resources by @daoradmin in https://github.com/Mjolner-ServiceNow/Rights-Management-App-Runbooks/pull/104
- docs: track ServiceNow blockers with Blocked by relations by @daoradmin in https://github.com/Mjolner-ServiceNow/Rights-Management-App-Runbooks/pull/114
- fix: retry in Invoke-RmaRestMethod with the caller's own headers by @daoradmin in https://github.com/Mjolner-ServiceNow/Rights-Management-App-Runbooks/pull/116
## [2.0.1] - 2026-09-24

### Fixed
- **Every module function that logged at Information and then returned a value returned
  the log line as well.** `Write-RmaLog` wrote Information records with `Write-Output`,
  which is the success stream, so `Connect-RmaServiceNow` handed back
  `@($line, $context)` and `Test-RmaPrerequisite` failed on `$context.BaseUri` under
  StrictMode. `Test-RmaPrerequisite`, `Connect-RmaGraph`, `Connect-RmaExchange`,
  `Set-RmaJobState` and `Invoke-RmaQueueLoop` all log before they return, so every
  runbook was affected, not only the health check. Information now goes to the
  information stream. The unit tests had mocked `Write-RmaLog` away wherever a return
  value was checked, which is why none of them saw it; `tests/Unit/Logging.Tests.ps1` now
  runs `Connect-RmaServiceNow` against the real logger.
- `Test-RmaHealth` could not be started: Azure Automation rejects a runbook that declares
  parameter sets (*"Parameter sets in runbooks are not supported in this release"*), and
  2.0.0 gave it three. The Entra ID pair and the Active Directory pair are now ordinary
  optional parameters, and the script body enforces what the sets did: at least one
  whole pair, half a pair fails the job naming the missing half, and `AdSecretName`
  without the AD pair is refused. `tests/Unit/RunbookDefinition.Tests.ps1` fails any
  runbook in `src/runbooks` that declares a parameter set.
- `Test-RmaHealth` could never pass. Under `Set-StrictMode -Version Latest`, reading a
  property through an empty collection throws, and it did so twice: the queue check read
  `.Count` of `Get-RmaPendingJob`'s result, which is nothing at all when the queue is empty
  (the normal state, since nothing queues `Test-RmaHealth` jobs), and the summary read
  `.Check` of the failed checks, which is empty when every check passes. Both are in 1.2.0
  and 2.0.0.
  `tests/Unit/Test-RmaHealth.Tests.ps1` now runs the script against mocks instead of
  reading its metadata, which is how both surfaced.
- A failed `Test-RmaHealth` was close to unreadable in the Automation job pane, which
  hid the one line that mattered. `Format-Table` cut each check's detail at the pane's
  width, so a Key Vault failure stopped at `(HTT.` before its status code. The failed
  summary was logged at Error as well as thrown, so the pane interleaved two error records
  with the table. And the pane prints ANSI escape codes literally, so both were wrapped in
  colour sequences. Each check is now one line with its full detail below it, the summary
  is logged at Information, and every runbook sets `$PSStyle.OutputRendering` to
  `PlainText`, which `tests/Unit/RunbookDefinition.Tests.ps1` requires.
- An array in a log record's `data` changed JSON type with its length. The redactor
  returned arrays unwrapped, so PowerShell unrolled them: an empty array was logged as
  `null` and a one-element array as a bare value. `Test-RmaHealth`'s `checks` was a string
  for a domain with one directory and an array for a domain with both, so a KQL
  `mv-expand` over it gave different results by domain. Arrays are now always logged as
  arrays.
- **Publishing a draft release no longer rebuilds its assets.** Clicking Publish creates the
  tag, the tag push ran the release workflow again, and it packaged the module afresh and
  replaced both the zip and the notes. `Compress-Archive` stores each file's modification
  time, which on a runner is the moment of checkout, so the new zip had a new hash: v2.0.0,
  installed from notes copied off the draft, failed its hash check with nothing installed.
  The first change below prevents it; the second would have made the rebuild harmless;
  the third closes a neighbouring gap:
  - `Get-RmaReleasePlan.ps1` tells published releases, drafts and bare tags apart. A tag
    push for a published release does nothing, and one that meets a draft fails with
    instructions. It also fails when `gh` cannot list releases, rather than reading that
    as "none exist".
  - `New-RmaModulePackage.ps1` writes the zip itself: entries in ordinal order, a fixed
    timestamp, contents only. The same module source gives the same SHA256.
  - Drafts are created with `target_commitish` set to the commit they were built from, so
    Publish tags that commit rather than whatever `main` has moved on to.

### Changed
- The runbooks require `RMA.Runbooks` 2.0.1. Install it on every Hybrid Worker before
  republishing them.

## [2.0.0] - 2026-09-24

### Added
- `docs/AZURE-RESOURCES.md` specifies ServiceNow's own app registration, which the
  application uses to publish runbooks and start jobs: Automation Contributor on the
  Automation Account only, no API permissions, and a credential that expires. The
  runbooks' app registration is now named as such, and the checklist's "no client secret"
  item says which of the two it means.
- `docs/AZURE-RESOURCES.md`, the specification of what to build in Azure: three resource
  groups (`rg-rma-automation-prod`, `rg-rma-shared-prod`, `rg-rma-workloads-prod`), every
  resource in them, the settings each one requires, the app registration's federated
  credential and API permissions, and the order to build them in. Every name ends in its
  environment. `INSTALLATION.md` step 1 now points at it
  instead of carrying its own shorter list, and the examples throughout use its names.

### Changed
- **Breaking: every configuration value is now a runbook parameter**, and the runbooks read
  nothing from ServiceNow but the command queue. The ServiceNow application already holds
  these values when it starts a job, so reading the domain record back at the start of
  every run cost a REST call and a failure point, and needed read access to one more
  table. The ServiceNow application and the workers must move to 2.0.0 together.
  - `Create-EntraUser` takes a new mandatory `TenantId`. `TenantId`, `ApplicationId` and
    `ManagedIdentityClientId` must be GUIDs, checked when the job binds its parameters
    rather than at token exchange.
  - `Test-RmaHealth` replaces `-IncludeActiveDirectory` with three parameter sets, one
    per combination of directories: `TenantId` and `ApplicationId` run the Graph check,
    `DomainController`, `AdUserName` and an optional `AdSecretName` run the AD check, and
    at least one pair is required. A domain with Entra switched off can therefore still be
    health-checked. The AD check now signs in with the AD service account from Key
    Vault instead of reading the RootDSE anonymously, so a wrong username or an expired
    password fails the health check rather than the first real job. The *Key Vault + ServiceNow + domain
    record* check is now *Key Vault + ServiceNow*.
  - `Test-RmaPrerequisite` loses `-DomainId` and `-RequireDomainField`, and its context no
    longer carries `DomainId` or `Domain`.
  - `Connect-RmaGraph` and `Connect-RmaExchange` take a mandatory `-TenantId` instead of
    reading it from the context.
  - `ARCHITECTURE.md` has a new *Runbook parameters* section listing every parameter, the
    ServiceNow domain record field it comes from, and why passwords, and only passwords,
    stay out of them.

### Removed
- `Get-RmaDomainConfig`. Nothing reads the domain record any more.
- Log Analytics, diagnostic settings, action groups and alert rules from the documentation.
  None of them is needed for the runbooks to run, and the ServiceNow application already
  tracks the status of every runbook job and flags the ones that fail.
  `RUNBOOK-OPERATIONS.md` now reads the job output in the Automation Account instead of
  querying Log Analytics, and describes each non-clean outcome by the stop reason or
  message a run logs rather than by an alert name. The checklist loses its Monitoring
  section.

### Fixed
- `docs/DEPLOYMENT.md` said to provision the workers before the runbooks, and why, but not
  what a mismatch looks like or what it costs. Both are now written down: `#Requires` is a
  parse-time directive, so the runbook body never runs, `Invoke-RmaQueueLoop` is never
  reached, no claim is attempted and queue rows stay at `status = 1` — a version mismatch
  postpones work rather than creating any. The error text is included verbatim because it
  says the module is **missing** even when it is installed and only the version differs,
  which sends whoever reads it looking for a failed installation.

## [1.2.0] - 2026-09-22

### Changed
- `Invoke-RmaQueueLoop` polls a batch of rows per request instead of one, and enters the
  batch at a random offset. Polling one row at a time made every worker contend for the
  same head of the queue: one won and the rest lost, every time, so adding workers raised
  the wasted-PATCH rate without raising throughput. Worse, a worker that kept losing the
  head row never reached the rows behind it and stopped with `claim-contention` having
  processed nothing while the queue was full — measured in `Invoke-RmaQueueLoop.Tests.ps1`,
  which runs the same fixture at `-BatchSize 1` (0 jobs done) and `-BatchSize 10` (5).
  New `-BatchSize` parameter, default 20; `Get-RmaPendingJob` already accepted up to 100
  and is unchanged.

- **Behaviour change:** `MaxConsecutiveSkips` now counts consecutive *batches* in which a
  claim was attempted and none was won, not individual lost claims, and its default drops
  from 25 to 5. Under batching the old meaning was actively misleading — losing most of a
  batch and winning the rest is a healthy outcome, and would have exhausted the budget
  within a single poll. The parameter name is unchanged, so no caller breaks; callers that
  pass an explicit value should divide it by roughly their batch size.

  Rows too malformed to claim now back the loop off without counting toward the ceiling,
  so a bad row can no longer be reported as contention. The stop stays bounded by
  `MaxMinutes`, as before.

  `MaxJobs` and `MaxMinutes` are now also checked between rows of a batch, so a large
  `BatchSize` cannot overshoot either cap.

### Added
- The release notes carry a second, clearly separate command for `-PruneUnpinned`.
  Pruning was documented only in `docs/INSTALLATION.md` and appeared in neither
  `docs/DEPLOYMENT.md`'s upgrade steps nor the block people now paste, so on the easiest
  path nothing was ever cleaned up — while the accumulation it prevents is the incident
  this repository was built around. It is kept out of the main block on purpose: it
  uninstalls things, and a destructive step does not belong in a command people run
  without reading.
- `Initialize-RmaWorker.ps1` ships as a release asset beside the module it installs, and
  the release notes carry a generated block that downloads it, checks its SHA256 and runs
  it against the verified package. A worker needs no checkout and no copied files.

  Deliberately not `iex (irm ...)`. `#Requires` is a parse-time directive for script files
  and is ignored when the text runs through `Invoke-Expression` — measured: a script with
  `#Requires -Version 99.0` is refused as a file and runs anyway through `iex` — so
  `-RunAsAdministrator` and `-Version 7.2` would both stop being enforced. Parameters
  cannot be passed that way either: `iex "$text -ModuleSource ..."` runs the body with its
  defaults and reports the error afterwards, having already installed modules. And a
  branch URL is mutable, so two workers provisioned a week apart would get different
  scripts, which is the opposite of what the version pinning here is for.
- `tests/Unit/ReleasePackage.Tests.ps1`, asserting that each published hash matches the
  artefact it describes and that the shipped script is byte-identical to the source. The
  hash in the notes is the only thing between a worker and a substituted payload.
- `build/Get-RmaReleasePlan.ps1` and a second entry point in `release.yml`. A push to
  `main` whose `ModuleVersion` has no release yet now **drafts** one, with the package and
  its SHA256 attached; a pushed `v*` tag still publishes. The last step stays human on
  purpose: a release here is not a marker but the artefact somebody installs on every
  Hybrid Worker by hand, and since `Assert-ModuleVersionBump.ps1` requires a bump on every
  module pull request, publishing automatically would put out one release per pull request
  and let release cadence follow merge tempo rather than whether the fleet is ready. A
  draft holds its `tag_name` without creating the tag, so nothing is public until someone
  publishes it. Covered by `tests/Unit/ReleasePlan.Tests.ps1`.
### Removed
- `scripts/Publish-RmaContent.ps1`. The ServiceNow app pulls the runbooks from this
  repository into the Automation Account, so the script published nothing anybody ran.

  The one safety property it carried — refusing to publish a runbook whose pinned
  `RMA.Runbooks` version disagrees with the module in the repository — is not lost; it
  moved earlier. `tests/Unit/PinnedModuleVersions.Tests.ps1` asserts the same thing in CI
  on every pull request, which matters more now, because the app publishes whatever is on
  `main` and `main` being self-consistent is the last check there is.

  What the script knew about Runtime environments is kept in `docs/INSTALLATION.md`, as a
  requirement on whatever does the importing rather than as a feature of a script: 7.4 and
  7.6 exist only in that experience, `-Type` stops at `PowerShell72`, the API refuses a
  `runtimeEnvironment` on a `PowerShell72` runbook, runbook type is immutable through PUT
  so a migration needs a PATCH first, and importing as a Draft keeps the live version
  serving if the import fails.

### Fixed
- **`docs/INSTALLATION.md` is now scoped to Azure only.** Setting up the ServiceNow
  application has its own guide, maintained outside this repository, and this one was
  duplicating part of it: step 1 had the reader confirm the application version, populate
  the domain record and check the integration account's permissions. That step is removed
  and the remaining nine renumbered.

  The guide now opens with a scope note saying to read the ServiceNow guide first, names
  the three values it produces (domain record sys_id, instance name, integration account
  username) in *Values to record*, and drops the ServiceNow administrator from the roles
  table because none of their work happens here. The two guides are to be merged into one
  end-to-end document once the solution is settled.

  `PRODUCTION-CHECKLIST.md`'s ServiceNow section is now a pointer to that guide and
  verifies nothing itself. The Azure-side consequence is still covered: the
  duplicate-execution test in section 7 proves the job claim works end to end, which is the
  behaviour that depends on the queue columns and on the conditional `PATCH` being atomic,
  so a ServiceNow-side problem still surfaces here rather than in production.
- **The installation guide described a scheduled design that was never how this works.**
  Every job is event-driven: ServiceNow writes a queue row and starts the runbook job that
  drains it. Step 10 had the customer create Azure Automation schedules for each runbook
  plus four offset hourly ones for the watchdog; all of it is removed, and the section now
  explains the event-driven flow and says to delete any schedules found in an existing
  installation, because a schedule competing with the application doubles claim contention
  for no gain.

  The same assumption was load-bearing in five other places and is corrected in each:
  `ARCHITECTURE.md`'s throughput formula (`workers × jobs-per-run ÷ schedule-interval`, of
  which the last term no longer exists), the emergency stop and drain procedure in
  `DEPLOYMENT.md`, the "stop everything" and alert-response guidance in
  `RUNBOOK-OPERATIONS.md`, two checklist items in `PRODUCTION-CHECKLIST.md`, and the
  docstrings of `Invoke-RmaQueueWatchdog.ps1` and `Test-RmaHealth.ps1`.

  The batched poll from the previous entry is unaffected, and matters more under this
  model rather than less: concurrency is now set by request arrival rather than by a worker
  count anyone configures, so overlapping runs are the normal case.
- Step 1 had the customer add `worker_id` and `claimed_at` to the command queue table by
  hand. They ship with the scoped application and arrive when it is updated. What is left
  in step 1 is the configuration only the customer can supply: the domain record and the
  integration account.
- Step 8 was headed *Publish the runbooks* under "Who: Contributor on the Automation
  Account", though its own body already said the application publishes them. The customer's
  only task there is creating the PowerShell 7.6 Runtime environment for the application to
  link them to.
- Step 9 had the customer trigger the health check by hand. The application runs it and
  surfaces the result in ServiceNow. The manual invocation is kept, demoted to what it
  actually is: a diagnostic for when the ServiceNow-side view is the thing that is broken.
- `docs/INSTALLATION.md` specified `claimed_at` as String (64). It must be a Date/Time
  field: `Invoke-RmaQueueWatchdog` queries it with the `RELATIVELT@minute@ago@` operator,
  and a date operator does not behave reliably against a string column. Caught before the
  column was built, which is the only reason it is a documentation fix rather than a
  migration.
- The `worker_id` / `claimed_at` blocker in `docs/PRODUCTION-CHECKLIST.md` and
  `docs/INSTALLATION.md` understated its own effect. It said the duplicate-execution
  protection would not work; in fact **nothing runs at all**. The Table API ignores unknown
  fields silently, so the claim `PATCH` appears to succeed and moves the row to Work in
  Progress, but the read-back finds no `worker_id`, every claim is lost, and rows strand
  with no terminal state. The difference matters: one reads as a missing safety net, the
  other as a full stop that also dirties the queue.
- `docs/ARCHITECTURE.md`'s scaling section implied that adding workers raises throughput
  because the claim makes it safe. The claim makes it *correct*; the batched poll is what
  makes it faster. Both are now stated, with `BatchSize` added as a fourth lever.
- The `job-claim-contention` response in `docs/RUNBOOK-OPERATIONS.md` described only one of
  its three causes. A ServiceNow instance failing every `PATCH` produces an identical
  summary to ordinary contention and is not harmless; the entry now separates them and says
  which log line tells them apart.
- `Initialize-RmaWorker.ps1 -WhatIf` failed on the URL path. The staging directory is
  created with `New-Item`, which honours `-WhatIf`, so it was never created, the download
  had nowhere to land, and the preview died on
  `Could not find a part of the path ...\package.zip`. The scratch operations inside that
  temp directory now run with `-WhatIf:$false`; the state changes `-WhatIf` is actually
  about stay behind `ShouldProcess`. Found by testing the `-WhatIf` advice in the new
  release notes before publishing it.

### Added (continued)
- `tests/Unit/PinnedModuleVersions.Tests.ps1` asserts that every runbook's `RMA.Runbooks`
  `RequiredVersion` matches the manifest. `Assert-ModuleVersionBump.ps1` requires the
  manifest to move but not the three `#Requires` lines that have to move with it, so a
  half-done bump passed CI and was caught only later by `Publish-RmaContent.ps1` — or
  would have produced a drafted release no runbook refers to.

## [1.1.0] - 2026-09-21

First release of the shared module. Everything below shipped in 1.0.0's development and
in the review that followed it; 1.1.0 is the first version a Hybrid Worker installs.

### Added
- `build/Assert-ModuleVersionBump.ps1`, run by CI on every pull request. If anything under
  `src/RMA.Runbooks` changed against the merge base, `ModuleVersion` must be greater.
  CONTRIBUTING.md claimed CI enforced this; the only check was in `release.yml` at tagging
  time, so an unbumped change passed pull-request CI and failed later in front of whoever
  was cutting the release. `Test-ModuleManifestIntegrity.ps1` is in the same new CI job,
  having also been documented as enforced while running only by hand.
- `tests/Unit/Identity.Tests.ps1`. `Get-RmaImdsToken`, `Test-RmaPrerequisite`,
  `Connect-RmaGraph` and `Connect-RmaExchange` were all at 0% line coverage — the identity
  path, which is the constraint the whole design turns on, was the one part with no tests,
  and the coverage floor was met on the back of the queue logic. Covers the `client_id`
  that stops IMDS returning the VM's system-assigned identity, the Automation sandbox
  branch, token cache isolation between tenants, the context contract between
  `Test-RmaPrerequisite` and the two Connect functions, and that Graph is handed a
  `SecureString` rather than a raw token. Line coverage is 92.9%, from 73.2%.
- `-ExpectedSha256` on `scripts/Initialize-RmaWorker.ps1`.
- `-MaxConsecutiveSkips` on `Invoke-RmaQueueLoop`.
- `tests/Unit/RmaRules.Tests.ps1`. The five custom analyzer rules are the gate's teeth and
  had no tests of their own; a rule that quietly matches nothing lets the build go green
  while the defect it exists to stop walks through. The CI test job now installs
  PSScriptAnalyzer so it can run them.
- `RMA.Runbooks` shared module replacing the per-runbook preamble.
- Atomic job claim (`Request-RmaJobClaim`) so a queued job can only be executed once.
- Guaranteed terminal state via `Invoke-RmaQueueLoop`, closing the stranded-job defect.
- Bounded queue loop with iteration and wall-clock limits.
- Structured logging with a correlation id per job.
- CI pipeline: PSScriptAnalyzer with custom rules, Pester and a coverage floor.
- Watchdog runbook that requeues jobs stranded in Work in Progress.
- `tests/Unit/PinnedModuleVersions.Tests.ps1`, asserting that every `RequiredVersion` a
  runbook declares matches what `Initialize-RmaWorker.ps1` installs, that the provisioner
  installs every third-party module the runbooks require, and that the Graph submodules stay
  on one version. The first two lists moved independently during the 7.6 upgrade, which
  would have failed every job at parse time.
- `scripts/Initialize-RmaWorkerHost.ps1`, which installs PowerShell 7.6 and sets the machine
  environment variable the Hybrid Worker extension uses to locate `pwsh.exe`. Without that
  variable a worker registers and reports healthy but starts no PowerShell 7 job, and
  `Initialize-RmaWorker.ps1` cannot set it because it requires PowerShell 7 to run at all.
  Older runtime version names are registered as aliases by default so runbooks can move to
  7.6 one at a time; `-SkipLegacyPaths` turns that off once they all have.

### Changed
- Modules are declared with `#Requires` and pinned versions instead of installed at run time.
- Runbooks are published on **PowerShell 7.6** instead of 7.2. 7.6 is the current PowerShell
  LTS, supported until 14 November 2028; 7.2 is already out of support in PowerShell and
  retires in Azure Automation on 30 September 2026, and 7.4 leaves support on 10 November 2026.
- `Publish-RmaContent.ps1` selects the interpreter through a **Runtime environment** rather
  than the `PowerShell72` runbook type, because 7.4 and 7.6 exist only in that experience:
  `Import-AzAutomationRunbook` stops at `PowerShell72` and the API rejects a
  `runtimeEnvironment` on a `PowerShell72` runbook. The `-RunbookType` parameter is replaced
  by `-RuntimeEnvironmentName` and `-RuntimeVersion`, and the named Runtime environment is
  verified to exist and be the expected version before anything is published. Runbooks
  published earlier as `PowerShell72` are migrated in place, since runbook type is immutable
  through PUT but can be changed by PATCH in the same call that sets the Runtime environment.
- Secrets move from Automation credential assets to Key Vault, read via managed identity.
- Pinned module set moved to `Microsoft.Graph.* 2.39.0` and `ExchangeOnlineManagement 3.10.1`,
  with the matching `#Requires` in the runbooks and the floor in `Set-RmaAppRegistration.ps1`.
  Graph submodules must share a version: they share `Microsoft.Graph.Core` and the
  Authentication module's assemblies, and a mixed set fails as missing cmdlets.
- `Microsoft.Graph.Beta.Users` is no longer installed. Nothing calls a `Get-MgBeta*` cmdlet,
  so no Beta submodule is needed at all; the docs and the production checklist no longer ask
  for one.

### Documentation
- `docs/INSTALLATION.md`: complete first-time setup guide for the customer, with the roles
  required at each step, the values to carry between steps, and a troubleshooting section
  organised by symptom.
- `docs/DEPLOYMENT.md` narrowed to updating an existing installation, so the two documents
  do not drift.
- `docs/INSTALLATION.md` step 4 split into host provisioning and module provisioning, and
  documents Azure Run Command as the way to reach a worker with no public IP. Run Command
  executes as local SYSTEM, the account the jobs use, so it cannot install to the wrong
  profile. Added a troubleshooting entry for a PowerShell 7 job that never starts.

### Fixed
- Responses are read through `Get-RmaProperty` everywhere, not almost everywhere. The
  helper exists because ServiceNow, IMDS and Graph are all shape-variable and an unguarded
  read throws under `Set-StrictMode -Version Latest`, but nine call sites still read
  directly. The worst was `$job.sys_id` in `Invoke-RmaQueueLoop`, outside the try/finally:
  one malformed row threw out of the loop and abandoned every remaining job. A row without
  a `sys_id` is now skipped and logged, and a row without an `input` payload fails that one
  job with a message naming the field.
- Two context shapes travelled through the module under one parameter name and one type,
  so passing the wrong one surfaced as a property-not-found far from the call.
  `Connect-RmaServiceNow` now returns an `Rma.ServiceNowContext` and `Test-RmaPrerequisite`
  an `Rma.Context` that also answers to the former, and each function declares which it
  takes with `[PSTypeName(...)]`. Handing `Connect-RmaGraph` a ServiceNow context now fails
  at parameter binding.
- `CustomRulePath` in `build/PSScriptAnalyzerSettings.psd1` never loaded the custom rules.
  A relative path in a settings file resolves against the current directory, so from
  anywhere but the repository root the run failed outright with "Cannot find path
  .../build/rules", and from the repository root the rules did not load at all — verified
  both ways. Removed; `build/Invoke-Analysis.ps1` passes `-CustomRulePath` explicitly,
  which is the mechanism that works. The `ExcludeRules` comment also described two rules
  other than the two excluded.
- `$env:COMPUTERNAME` is `[Environment]::MachineName`. The former is null off Windows, so
  the worker id in the log and in the claim read-back was `/local` on a Linux runner.
- `Join-Path $modulesRoot "RMA.Runbooks\$version"` had a literal backslash three lines
  below an explicit non-Windows branch. PowerShell normalises it, so this was style rather
  than a break, but the house rule says no literal separators and the file argued both
  ways at once.
- `[CmdletBinding()]` and validated parameters on `Add-Check`, `Invoke-AutomationApi` and
  `Invoke-RmaRequeue`, and `-ErrorAction Stop` on the `Invoke-RestMethod` inside
  `Get-RmaImdsToken`'s try.
- `Get-RmaAccessToken` could hand one tenant a token minted for another. The cache key was
  parameter set, resource and managed identity client id; `ApplicationId` and `TenantId`
  were missing, so two federated calls for the same scope through the same managed
  identity but a different app registration shared one entry. Multi-domain is the normal
  case here, which is what made this reachable.
- `Set-RmaAppRegistration.ps1` could not run with `-WhatIf` on a tenant where the
  application did not exist yet. The create was skipped, `$app` stayed `$null`, and the
  next line threw under `Set-StrictMode -Version Latest` — so the switch was unusable on a
  first run, which is exactly when you want to see what it would do. The reads that need a
  real object id are now skipped under `-WhatIf` and every planned operation is printed.
- OData string literals are escaped. `Set-RmaAppRegistration.ps1` interpolated
  `-DisplayName` and `Create-EntraUser.ps1` the payload's `username` straight into a
  `$filter`; a single quote — legitimate in a name like O'Brien — changed what the filter
  matched, which silently turned the idempotency check into no check. `username` is also
  validated against the local part Entra accepts, so a value carrying spaces or brackets
  is refused before it reaches Graph.
- `Initialize-RmaWorker.ps1` installs an unverified package no longer. `-ExpectedSha256`
  is checked before the archive is expanded; without it the script warns instead of going
  quiet. This is the one point where code from off the machine is written into
  `Program Files` as administrator, and the release already published a SHA256 that
  nothing compared. The release notes now show the verified form.
- `Get-RmaWorkerId` lived in `Public/Request-RmaJobClaim.ps1` and was never listed in
  `FunctionsToExport`, so it looked exported and was unreachable from a runbook. It is in
  `Private/` now. `Test-ModuleManifestIntegrity.ps1` could not see it because it compared
  file names; it now reads functions from the AST and checks `.SYNOPSIS` and
  `[CmdletBinding()]` per function rather than once per file.
- `build/Invoke-Tests.ps1` caps Pester with `-MaximumVersion 5.99.99` and prints the
  version it loaded. `#Requires -Modules @{ ModuleVersion = '5.5.0' }` is a floor, not a
  pin, so a machine with Pester 6 installed ran the suite on a different major version
  than CI's 5.8.0. The house rules said the version was pinned; it was not.
- `Invoke-RmaQueueLoop` polled without bound when it could not claim a job. A lost claim
  leaves the row Pending, so the next poll returns the same job; nothing incremented, so
  `MaxJobs` never applied, the empty-poll exit never triggered, and there was no sleep on
  that path. Measured at 90,637 polls in 60 seconds against a claim that always failed —
  and `Request-RmaJobClaim` returns `$false` precisely when ServiceNow is failing the
  PATCH, so the flood arrived when the instance was already struggling. Lost claims are
  now backed off, and `-MaxConsecutiveSkips` (default 25) stops the loop with
  `StopReason = 'claim-contention'`.
- `Write-RmaLog -Level Debug` discarded every record. It called
  `Write-Verbose $line -Verbose:$false`, which forces the preference off for that call, so
  no Debug record was reachable by any caller under any preference. Among them was
  'Job claim lost to another worker' — the one line that would have made the loop above
  visible in the job log. Debug now goes to the verbose stream and honours the caller.
- `build/Invoke-Analysis.ps1` reported success while Error findings were on screen.
  `-FailOn` took an unvalidated `[string[]]`, so under `pwsh -File` the literal string
  `Error,Warning` bound as one value that matched no severity. Verified against four Error
  findings, which the gate passed. `-FailOn` is now a `ValidateSet`, turning the silent
  pass into a binding failure.
- `RmaAvoidUnredactedObjectLogging` did not cover the variable names this repository uses.
  It matched `$ParameterObject` and `$Payload` from the previous library, but
  `Invoke-RmaQueueLoop` decodes the payload into `$parameters` and hands it to the body as
  `$p` — the name every runbook copies from `Create-EntraUser.ps1`. `Write-Output $p` with
  a password in it passed the gate. The name list now covers `$parameters`, `$p`, `$job`,
  `$response`, `$token` and `$assertion`.
- `Initialize-RmaWorker.ps1` could not run with `-WhatIf`, and silently skipped
  RSAT-AD-PowerShell without it. `ServerManager` has no PowerShell 7 build, so PowerShell 7
  loads it through the Windows PowerShell compatibility shim, which stages a proxy module
  with `Copy-Item`; under `-WhatIf` those copies are simulated, the module never loads, and
  `Get-WindowsFeature` fails. With `-ErrorAction SilentlyContinue` it returned `$null` and
  the script reported the feature already present while installing nothing. It now tests for
  the `ActiveDirectory` module, which is what the runbooks actually require, and verifies the
  module is discoverable after installing the feature.
- `.gitignore` coverage patterns were lowercase and would not have matched `Coverage.xml`
  on a case-sensitive filesystem, so CI on Linux could have committed test output.
- Corrected the scheduling guidance throughout. Azure Automation schedules cannot run more
  often than hourly; a 15 minute cadence needs four offset hourly schedules. The previous
  text asked for an interval the platform does not offer.
- `RMA.Runbooks` is installed on the Hybrid Worker by `Initialize-RmaWorker.ps1`, not
  imported into the Automation Account. An Automation Account module is available to Azure
  sandbox jobs only; a Hybrid Worker resolves modules from its own `PSModulePath`, so the
  earlier approach would have looked correct while every runbook failed at `#Requires`.
- `Publish-RmaContent.ps1` now refuses to publish a runbook whose pinned `RMA.Runbooks`
  version disagrees with the module in the repository.

### Removed
- `MSAL.PS` dependency.
- Runtime `Install-Module` calls.
- Module import into the Automation Account, and the staging storage account that served it.
