# Odawara86 · PLAYER 21.10

[Релиз для пользователей с доступом через GitHub](https://github.com/MotleyTrial48/Odawara86-Player/releases/tag/v21.10)

Для доступа по SSH используй инструкцию ниже. Ключ Deploy Key работает через Git. Он не даёт доступа к странице релиза через браузер.


Установи Git for Windows с Git LFS и OpenSSH, если их ещё нет.
https://gitforwindows.org/
Открой PowerShell. Команды ниже выполняй на своём компьютере.

1. Создай отдельный ключ для игры. Если он уже есть, команда сохранит его.

```powershell
$key = Join-Path $HOME '.ssh\odawara86'
New-Item -ItemType Directory -Force (Split-Path $key) | Out-Null
if (!(Test-Path $key) -and !(Test-Path "$key.pub")) { ssh-keygen -t ed25519 -C odawara86 -f $key }
Get-Content "$key.pub"
```

Отправь владельцу игры только строку, которая начинается с ssh-ed25519, и свой ник.
Файл odawara86 без расширения и пароль оставь у себя. Для каждого игрока нужен свой ключ.

2. Дождись, пока владелец добавит твой открытый ключ. В новой папке открой PowerShell и выполни команды ниже. При первом подключении проверь отпечаток GitHub Ed25519 перед подтверждением.
SHA256:+DiY3wvvV6TuJJhbpZisF/zLDA0zPMSvHdkr4UvCOqU
https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/githubs-ssh-key-fingerprints

```powershell
git lfs version
$env:GIT_SSH_COMMAND = 'ssh -o HostKeyAlgorithms=ssh-ed25519 -o IdentitiesOnly=yes -i "' + ($HOME.Replace('\','/')) + '/.ssh/odawara86"'
git clone --single-branch --branch player/21.10 git@github.com:MotleyTrial48/Odawara86-Player.git Odawara86-21.10
if ($LASTEXITCODE) { throw 'Clone failed' }
git -C Odawara86-21.10 lfs pull
if ($LASTEXITCODE) { throw 'Git LFS download failed' }
$zip = '.\Odawara86-21.10\Odawara86-PLAYER-21.10.zip'
if ((Get-FileHash $zip -Algorithm SHA256).Hash -ne 'FB341CA3FA4E16C8AE52627238A676E97B55A9DFEE6313A30619BE7B4385AD0C') { throw 'ZIP checksum mismatch' }
Expand-Archive -LiteralPath $zip -DestinationPath '.\Odawara86-21.10\Windows'
Remove-Item Env:GIT_SSH_COMMAND
```

Открой Odawara86-21.10\Windows и запусти Odawara86.exe. Для игры по сети прочитай «Сетевая игра.txt».
