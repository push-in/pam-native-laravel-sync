# Changelog

## 0.3.0 - Unreleased

### Changed (breaking)

- Requires `pushinbr/pam-native-sync-laravel` `^0.3.3`, the first release
  that binds sync cursors to the authenticated subject and keeps a
  collection handler's exception messages away from the client. The previous
  range, `^0.2`, matched only 0.2.0, which has both flaws and no longer
  installs: it requires `pushinbr/pam-native` `^0.6.1`, and the oldest
  release on Packagist is 0.8.9.
- Coming from 0.2, the server package is an ordinary Laravel library:
  - PHP `^8.5` is required.
  - Its Composer `type` is `library` instead of `pam-native-plugin`, and it
    no longer requires `pushinbr/pam-native` or `pushinbr/pam-native-sync`.
  - `Pam\Native\LaravelSync\Transport\LaravelSyncTransport` is removed. The
    mobile app installs its own sync client, such as
    [`pushinbr/pam-native-sync`](https://github.com/push-in/pam-native-sync),
    and talks to the Laravel endpoints over HTTP.

  Follow [Migrate an existing project](README.md#migrate) and the
  [PAM Native Sync for Laravel README](https://github.com/push-in/pam-native-sync-laravel#readme).
