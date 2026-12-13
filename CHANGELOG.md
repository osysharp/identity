# Osysharp.Identity — changes

## 1.0.0
- Grouped into classes (`osy restructure`). Calls move:
  - `CurrentPrincipal()` → `Principal.Current()`
  - `IsOfferedRole(…)` → `RoleChoice.IsOffered(…)`
  - `IsUnreachableAddress(…)` → `AccountAddress.IsUnreachable(…)`
  - `LooksLikeEmail(…)` → `AccountAddress.LooksValid(…)`
  - `NormalisedEmail(…)` → `AccountAddress.Normalised(…)`
  - `OfferedRoles(…)` → `RoleChoice.Offered(…)`
  - `PersonName(p)` → `p.PersonName()`
  - `RoleLabel(…)` → `RoleChoice.LabelOf(…)`
- The policy moves too, onto `RoleGrant`: `IsAuthenticator` → `RoleGrant.IsAuthenticator`. Write
  `allow … when RoleGrant.IsAuthenticator`; who it admits is unchanged.
- No longer public, so a project cannot call it: `HeldThere(…)`. It is the package's own now.
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.Identity@1;`, then the calls above.

## 0.12.0
- The directory no longer shows account activity. Everybody signed in still reads every account's `DisplayName` and
  `Email`; `LastLoginAt`, `EmailVerifiedAt`, `ApiKeyUsedAt` and `ApiKey2UsedAt` now read as null except to the account
  itself, the sign-in flow (`IsAuthenticator`), a kit's run that keeps the account's keys or switches it off
  (`KeepsApiKeys`, `DeactivatesAccounts`), whoever looks after the app's people (`ManagesPeople`) and whoever the app
  names for that account (`ReadsAccountActivityOf`). A filter or a count over one of these columns sees what a read sees.
- `virtual policy ManagesPeople => false;`: who looks after the app's people. `Osysharp.UserManagement` asks the app the
  same question, so an app with the user manager, which defines it already, needs no change for its people pages.
- `virtual policy ReadsAccountActivityOf(Guid account) => false;`: who else reads one account's activity, asked per
  account, such as the person who answers for an integration:
  `policy ReadsAccountActivityOf(Guid account) => Integration.Any(i => i.Id == account && i.Owner == user);`. An app that
  showed "last signed in" to everybody writes `policy ReadsAccountActivityOf(Guid account) => true;`.
