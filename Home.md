# Trinitas OS User Guide

*In nomine Patris, et Filii, et Spiritus Sancti.* Welcome! This guide helps you try, install and use Trinitas OS.

## 1. Try Trinitas from a USB stick
1. Download the ISO and its `.sha256` file from [SourceForge](https://sourceforge.net/projects/trinitas-os/files/).
2. Check the download. Windows (PowerShell): `Get-FileHash trinitas-1.0-x86_64.iso` and compare with the `.sha256` file. Linux: `sha256sum -c trinitas-1.0-x86_64.iso.sha256`.
3. Write the ISO to a USB stick (4 GB or larger) with **Rufus** (choose *DD image mode*), **balenaEtcher** or **Ventoy**. This erases the stick.
4. Restart the computer and open the boot menu (usually **F12**, **F9**, **F2** or **Esc**). Choose the USB stick.
5. Choose **Trinitas OS live**. The desktop starts by itself - nothing on your computer is changed.

## 2. Install Trinitas
1. On the welcome window click **Install Trinitas OS** (also in the Start menu).
2. Choose your language, time zone and keyboard.
3. Choose a disk: **Erase disk** uses the whole disk; **Install alongside** keeps Windows; **Manual** is for experts. Back up your files first.
4. Type your name, a computer name and a password.
5. Check the summary, press **Install**, and restart when it finishes. Remove the USB stick.

## 3. The desktop
- **Start button** (bottom-left) or the **Windows key**: all programs, favourites and search.
- **Taskbar** (bottom): open windows, network, sound, notifications, clock.
- **Trinitas Centre** (Start menu): the one place to set up your computer.

## 4. Bibles and books
- Open **BibleTime** or **Xiphos** from the Start menu. Already installed: Douay-Rheims, Catholic Public Domain Version, King James with Apocrypha, Berean Standard Bible, Treasury of Scripture Knowledge, *Catena Aurea*, Book of Jubilees, KingComments, Chesterton's *Orthodoxy* and *Heretics*.
- **More Bibles:** Trinitas Centre > *Bibles & Books*. Type your language (e.g. *Swahili*, *Kikuyu*, *Latin*), tick the Bibles you want and press *Download*. Needs internet. Reopen BibleTime/Xiphos afterwards.

## 5. Wallpaper and colours
Trinitas Centre > *Wallpaper & Colours*:
- **Trinitas blue** is the default.
- **Automatic** follows the Church's year: violet in Advent and Lent, white & gold at Christmas and Easter, green in Ordinary Time, red at Pentecost, rose on Gaudete and Laetare Sundays.
- Click any picture in the gallery to use it as your wallpaper, or choose your own picture.

## 6. Conky (desktop information panel)
Off by default. Trinitas Centre > *Conky*: switch it on, then choose what it shows (date, season, verse of the day, computer status, or a big clock), where it sits, its size and colours, and press **Apply**.

## 7. Taskbar and desktop
Trinitas Centre > *Taskbar & Desktop*: taskbar at the top or bottom and its size, window buttons on the left or right, window effects on/off (off is faster on old computers), number of workspaces, desktop icons, text size and screen scaling.

## 8. Updates
Trinitas Centre > *Updates*: **Check now**, then **Install all updates** (type your password). Turn on *Check every day* to be told when updates are ready. Making a **restore point** with Timeshift before big updates is a good habit.

## 9. More programs
Trinitas Centre > *More Apps* installs Calibre, Anki, GIMP, Inkscape, Krita, Scribus, Audacity, Kdenlive, OBS Studio, Thunderbird, Element and GnuCash with one click. Any program in the Arch Linux repositories can also be installed with `sudo pacman -S name`.

## 10. Getting help
- Problems and ideas: [GitHub Issues](https://github.com/newsparkproductions-19/trinitas-os/issues)
- Trinitas is based on Arch Linux; the [ArchWiki](https://wiki.archlinux.org) answers almost any technical question.
