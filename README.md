# Odawara86 · PLAYER 21.10

[Скачать ZIP через браузер](https://github.com/MotleyTrial48/Odawara86-Player/releases/download/v21.10/Odawara86-PLAYER-21.10.zip) могут участники с доступом к приватному репозиторию через аккаунт GitHub.

Для общего ключа SSH положите `odawara86_group` и `Download-Player.cmd` в отдельную папку, установите [Git for Windows](https://gitforwindows.org/) с Git LFS и запустите `Download-Player.cmd`. Храните ключ отдельно от игры и не публикуйте его.

## Скачивание вручную с общим ключом в PowerShell

Откройте PowerShell в папке с `odawara86_group`. При первом подключении сверьте отпечаток с [официальным списком GitHub](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/githubs-ssh-key-fingerprints).

```powershell
$env:GIT_SSH_COMMAND = 'ssh -o IdentitiesOnly=yes -i "' + (Resolve-Path .\odawara86_group).Path.Replace('\','/') + '"'
git clone --single-branch--branch player/21.10 git@github.com:MotleyTrial48/Odawara86-Player.git Odawara86-21.10
if ($LASTEXITCODE) { throw 'Clone failed' }
git -C Odawara86-21.10 lfs pull
if ($LASTEXITCODE) { throw 'Git LFS download failed' }
$zip = '.\Odawara86-21.10\Odawara86-PLAYER-21.10.zip'
if ((Get-FileHash $zip -Algorithm SHA256).Hash -ne 'FB341CA3FA4E16C8AE52627238A676E97B55A9DFEE6313A30619BE7B4385AD0C') { throw 'ZIP checksum mismatch' }
Expand-Archive -LiteralPath $zip -DestinationPath '.\Odawara86-21.10\Windows'
Remove-Item Env:GIT_SSH_COMMAND
```

Запустите `Odawara86-21.10\Windows\Odawara86.exe`. Для сетевой гонки прочтите «Сетевая игра.txt».

Полный ZIP занимает 375 319 348 байт. Если при скачивании через Code → Download ZIP внутри оказался ZIP размером 134 байта, это указатель Git LFS. Скачайте сборку одним из способов выше.
