# plymouth-theme-win2k

A Plymouth boot theme imitating the classic Windows 2000 startup screen.

## Preview

![Preview](preview.webp)

## Installation

Clone the repository:

```bash
git clone https://github.com/determ1ne/plymouth-theme-win2k
cd plymouth-theme-win2k
```

Copy the theme files:

```bash
sudo cp -r win2k /usr/share/plymouth/themes/win2k
```

Enable the theme:

```bash
sudo plymouth-set-default-theme -R win2k
```
