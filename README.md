# Umami Pantry

Umami Pantry is a native Haiku package repository for x86_64. Browse and install its apps with HaikuDepot.

## Add Pantry to Haiku

1. Open **Repositories** in Haiku's preferences.
2. Add this URL and make sure the **Umami** repository is enabled:

   ```text
   https://raw.githubusercontent.com/sikosis/umami-pantry/main/repository/x86_64/current
   ```

3. Open **HaikuDepot** and search for the app you want. If HaikuDepot is already open, choose **HaikuDepot → Refresh repositories**.

[Browse the packages currently in Pantry](repository/x86_64/current/packages).

## Publish a package

Maintainers with write access to this repository can publish from Haiku using the [Umami CLI](https://github.com/sikosis/umami):

```sh
umami publish /path/to/myapp-1.0-1-x86_64.hpkg
```

The HPKG's filename must match its embedded name, version, and architecture. Its embedded vendor must match Pantry's `Sikosis` vendor. Umami validates the package, rebuilds and checks the repository index, then asks before pushing to `main`. Use a new package version or revision for updates.

The live feed contains `repo.info`, `repo`, `repo.sha256`, and the `packages/` directory under [`repository/x86_64/current`](repository/x86_64/current).
