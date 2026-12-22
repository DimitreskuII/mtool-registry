# MTool module registry (packages)

Public package registry for MTool modules. Branch `main` contains only
`packages/<id>-<version>.mtpkg`; the signed catalog is published to `gh-pages`
by the maintainer's private pipeline.

## Publishing a module

```cmd
mtool pack path\to\module
mtool registry-check path\to\module\dist-packages\<id>-<version>.mtpkg
mtool publish path\to\module\dist-packages\<id>-<version>.mtpkg
```

`mtool publish` needs a GitHub token (`GITHUB_TOKEN` / `GH_TOKEN` or an
authorized `gh`) with the `public_repo` scope. It forks this repository,
pushes the branch `publish/<id>-<version>` and opens a Pull Request. You can
also do this manually: fork, add `packages/<id>-<version>.mtpkg` to `main`
and open a PR.

Requirements for a PR:

- only `packages/<id>-<version>.mtpkg` may be added or updated (removals are rejected);
- the package must be signed with your author key and pass `mtool registry-check packages`;
- the version must not be published yet — bump `version` in `manifest.json` to update.

After green checks the PR is merged automatically; the package is attached to
the GitHub Release `pkg-<id>-<version>` and the catalog is re-signed. New
authors are shown as unverified ("New author") until 14 days and 5 downloads;
see `docs/STORE.md` in the MTool repository.

## Публикация модуля (кратко)

```cmd
mtool publish путь\к\<id>-<version>.mtpkg
```

Нужен токен GitHub (`GITHUB_TOKEN` / `GH_TOKEN` или авторизованный `gh`).
В PR допускается только добавление/обновление `packages/<id>-<version>.mtpkg`.
После зелёных проверок PR мёржится автоматически, пакет попадает в GitHub
Release `pkg-<id>-<version>`, а каталог переподписывается мейнтейнером.
