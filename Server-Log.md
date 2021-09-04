# Server log

**WHEN UPDATED**, copy contents to kde-weblate wiki as well: https://github.com/subins2000/kde-weblate/wiki/

## 2021-09-04

* Deleted kcoreaddons, added it to intermediary repo, re-added project now using git
* Added discover, dolphin, systemsettings

## 2021-08-27

* No change in server

## 2021-08-12

* Added kcoreaddons, kio, kxmgui ALL MANUALLY. NOT LINKED TO GIT REPO. MERGE THEM MANUALLY

## 2021-08-07

* Created new server in Oracle cloud
* Updated intermediary repository
* According to `kde-workspace @ Weblate.pdf`, locked down components that have already completed review :
```
freespacenotifier
kcm_feedback
kcminit
kcm_translations
kio5_applications
kio_desktop
libkworkspace
phonon_kde_plugin
plasma_applet_org.kde.plasma.icon
plasma_applet_org.kde.plasma.lock_logout
plasma_wallpaper_org.kde.color
soliduiserver5
systemmonitor
```
```python
from weblate.trans.models import Component;
for c in Component.objects.all():
  if c.name in ["freespacenotifier", "kcm_feedback", "kcminit", "kcm_translations", "kio5_applications", "kio_desktop", "libkworkspace", "phonon_kde_plugin", "plasma_applet_org.kde.plasma.icon", "plasma_applet_org.kde.plasma.lock_logout", "plasma_wallpaper_org.kde.color", "soliduiserver5", "systemmonitor"]:
    c.do_lock(user=None)
    c.save()
```