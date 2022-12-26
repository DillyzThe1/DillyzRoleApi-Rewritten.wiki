# Changelog
## Latest Commit
*NOTE: Latest commit as of writing is currently [7d4c991](https://github.com/DillyzThe1/DillyzRoleApi-Rewritten/commit/7d4c9915c6f0def1e466f02e2a8236414f581689)!*<br>
[[Repository Differences]](https://github.com/DillyzThe1/DillyzRoleApi-Rewritten/compare/2.0.0...main)
- Removed debug Jester/Sheriff code built into the API. This is unwanted due to `ClassicRolePackage.dll`.
- Fixed README to actually contain wiki link.
- Eject texts now acknowledge plural nouns in grammar.
- Role count/chance settings no longer send `string`s of themselves.
- Advanced role settings causing error spam on client side has been resolved.
- [System.String.Substring invalid length spam](https://github.com/DillyzThe1/DillyzRoleApi-Rewritten/issues/1) has been resolved.
- `DillyzUtil.SafeSubString()` now exists. *Will be added to the wiki in the next release.*
- FreePlay shows role descriptions and whatnot correctly now.
- FreePlay shows and allows custom roles inside of the laptop now.
- Custom buttons are no longer all always available in FreePlay, as now you can select custom roles anyway.
- Both target buttons and non-target buttons prevent usage while inside of a ventilation system.
## v2.0.0
- Initial Release