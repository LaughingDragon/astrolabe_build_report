# Astrolabe Build Report

A Drupal module that adds a private **Build Report** content type: a place to
keep build, change or project reports on the site itself without any of them
being visible to the public.

Privacy is enforced in two layers, so neither a direct URL nor a listing can
reveal a report:

- `hook_node_access()` forbids viewing a single Build Report without the
  **View Build Report content** permission (published reports) or **View own
  unpublished Build Report content** (your own drafts).
- Node access grants cover Views, search and anything else that uses the
  `node_access` query tag. Build Reports carry only this module's grants;
  grant rows from other node access modules are removed for this bundle, so a
  per-role setting in another module cannot reopen them.

Users with **Bypass content access control** (normally Administrators) can
always see every report.

The content type has a body field and an optional **Phase** number, shown as
"Phase N".

## Requirements

- Drupal 10 or 11
- Core modules: Node, Text

## Installation

Place the module in `modules/custom/astrolabe_build_report` (or require it
with Composer from this repository), then enable it:

```
drush en astrolabe_build_report
```

Installing and uninstalling rebuild node access permissions, which can take a
while on a site with a lot of content.

## Configuration

- Grant **View Build Report content** only to trusted roles. Both permissions
  are marked as restricted.
- Create reports at Content > Add content > Build Report.

## License

GPL-2.0-or-later. See LICENSE.

## Author

Liam P. Ward
