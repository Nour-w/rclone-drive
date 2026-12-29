# rclone-drive

The public pages of a personal Google Drive connection for [rclone](https://rclone.org/): an about page, a privacy policy and terms of service. They are served with GitHub Pages at <https://nour-w.github.io/rclone-drive/>.

| File | Page |
|---|---|
| `index.html` | About |
| `privacy.html` | Privacy policy |
| `terms.html` | Terms of service |
| `style.css` | The one stylesheet all three share |

The pages are plain HTML with no scripts. No credentials or configuration belong in this repository: `.githooks/pre-commit` blocks common secret formats, and every clone must run `git config core.hooksPath .githooks` once.
