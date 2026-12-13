Result
Your fork is 938 upstream commits behind and 30 commits ahead. It contains FixIT branding, server configuration, workflow, packaging, and submodule changes.

Removed or broken upstream features
CLI feature removed in commit 37141afec: removes the rustdesk --option and password/port-forward CLI implementation.
Plugin framework removed in commit d1da05c4d: deletes plugin APIs, plugin settings UI, and related dependencies.
RDP sharing option removed in commit a3670b731.
Home-directory peer option removed in commit e08da096d.
Linux headless/AppImage/Flatpak feature structure removed earlier, though separate AppImage and Flatpak support still exist.
No evidence shows OSS client functions being converted into paywalled features. RustDesk Pro server limitations remain separate server-side features.

Open issue worsening behavior
Issue #16728 reports that rustdesk --option can overwrite unrelated configuration due to stale IPC/config fallback. However, upstream has now removed the CLI feature entirely.

Sync assessment
A sync is technically possible, but not safe with a direct push or merge. A merge test found conflicts in 17 areas, including:

Build and release workflows
Cargo.toml
Flatpak manifest
Android, iOS, and Windows manifests
RPM/DEB packaging
Windows icons
libs/hbb_common submodule
Windows/macOS update scripts
I did not modify or push your repository. Before syncing:

Create a backup branch.
Merge upstream in a test branch.
Preserve the FixIT branding and server defaults in conflicting files.
Run builds and retain the fork’s hbb_common fork intentionally.
Only merge to master after manual conflict resolution and testing.
