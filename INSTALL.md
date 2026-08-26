# Installing ygrid on Windows

ygrid is a day planner — a calendar, goals, and a focus timer that sync to your
own account. This page is for installing it from a downloaded file rather than
from the Microsoft Store.

**You need:** Windows 10 or 11, about 300 MB of disk, and an internet connection
for the first sign-in.

**You do not need** administrator rights. ygrid installs into your own user
folder (`%LOCALAPPDATA%\Programs\ygrid`) and never asks for elevation, so it
works on a laptop where you cannot install normal software.

## 1. Download

Get `ygrid-Setup-<version>.exe` from the latest release:

    https://github.com/Alpaga3000/ygrid-releases/releases/latest

## 2. Run it, and expect a warning

ygrid is not code-signed, so Windows shows a blue box reading **"Windows
protected your PC"** with only a *Don't run* button visible.

> Click **More info**, then **Run anyway**.

This is what Windows shows for any program whose publisher has not bought a
code-signing certificate. It is not a virus warning and it does not mean
anything was detected — SmartScreen is reporting that it does not recognise the
publisher, which for a small independent app is simply true. If you would rather
verify the file than take that on faith, see *Checking the download* below.

The installer then asks where to put the app and creates a Start-menu entry.

## 3. Sign in

ygrid needs an account — there is no offline-only mode, because your schedule
syncs between the desktop app and your other devices. Choose **Sign up**, enter
an email and a password, and confirm the link that arrives by email. The address
has to be confirmed before you can sign in.

Your data is yours: what you create is visible only to your own account.
Privacy policy:
https://exwyieocgigrhkjuhutw.supabase.co/functions/v1/privacy

## Updates happen by themselves

**You will not need to download this file again for most updates.** ygrid checks
for updates in the background and installs them silently; the next time you open
the app, it is up to date. Nothing interrupts you, and there is no reinstall.

You only need a new installer when the release notes say so — that is rare, and
it means the change was to the Windows app itself rather than to what it shows.

Settings shows which version you are running, and offers a way back to the
built-in version if an update ever misbehaves.

## Checking the download (optional)

Every release lists the SHA-256 of its installer. To confirm the file you
downloaded is byte-for-byte that file, open PowerShell in your Downloads folder:

    Get-FileHash .\ygrid-Setup-1.0.0.exe -Algorithm SHA256

Compare the result with the `sha256` line on the release page. If they match,
the download is intact and unmodified.

## If Windows refuses to run it at all

If you get a message that an administrator has blocked the app, or the file
simply will not start and there is no *Run anyway* option, the machine likely
has **Smart App Control** turned on. That feature blocks unsigned programs
outright rather than warning about them, and it appears mostly on newly-set-up
Windows 11 machines.

Turning it off is permanent — Windows will not let you turn it back on without
reinstalling — so it is not something to do casually for one app. On a machine
like that, ygrid is not a good fit yet.

## Uninstalling

Settings → Apps → Installed apps → ygrid → Uninstall. Or run `Uninstall ygrid.exe`
from the install folder. Your data stays in your account and comes back if you
reinstall.
