# rockyflux scoop bucket

Personal [Scoop](https://scoop.sh) bucket for apps published under [rockyflux](https://github.com/rockyflux).

## Add the bucket

```powershell
scoop bucket add rockyflux https://github.com/rockyflux/scoop-bucket
```

## Install QuickText

```powershell
scoop install rockyflux/quicktext
```

Update later with:

```powershell
scoop update quicktext
```

## Apps

| App | Manifest | Source |
| --- | --- | --- |
| QuickText | [`bucket/quicktext.json`](bucket/quicktext.json) | [rockyflux/QuickText](https://github.com/rockyflux/QuickText) — self-contained `*-win-x64.zip` |

QuickText runs in installed mode under Scoop (settings in `%APPDATA%\QuickText`). Do not place a `QuickText.portable` marker in the Scoop app directory.
