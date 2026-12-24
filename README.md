<div align="center">

<h1>Package Monitor</h1>

[![release](https://img.shields.io/pypi/v/aa-package-monitor?label=release)](https://pypi.org/project/aa-package-monitor/)
[![python](https://img.shields.io/pypi/pyversions/aa-package-monitor)](https://pypi.org/project/aa-package-monitor/)
[![alliance auth](https://img.shields.io/badge/alliance_auth-4.x_%7C_5.x-blue)](https://gitlab.com/allianceauth/allianceauth)
[![CI/CD](https://github.com/AllianceAuth-Apps/aa-package-monitor/actions/workflows/main.yaml/badge.svg)](https://github.com/AllianceAuth-Apps/aa-package-monitor/actions/workflows/main.yaml)
[![codecov](https://codecov.io/github/AllianceAuth-Apps/aa-package-monitor/graph/badge.svg?token=P2EVV0BYGQ)](https://codecov.io/github/AllianceAuth-Apps/aa-package-monitor)

Keep your Alliance Auth installation up to date and get notified about updates.<br>
Built for Alliance Auth.

**[Installation](#installation)** · **[User Guide](#user-guide)** · **[Discord](https://discord.gg/zmh52wnfvM)**

<img src="https://raw.githubusercontent.com/AllianceAuth-Apps/aa-package-monitor/main/assets/package_list.png" width="700" alt="Package Monitor package list">
<br><br>

</div>

## Features

- **Package list**: See all installed packages with their Django apps and copy the `pip install` command for outdated ones
- **Package selection**: Monitor all packages or only those with Django apps, plus packages you include by name
- **Safe updates**: Get only stable releases that fit all requirements
- **Notifications**: Notify admins about updates, immediately or on a schedule
- **CLI tool**: Use key features from the command line, e.g. for scripting
- **Multilingual**: English · Deutsch · Русский

> [!NOTE]
> Package Monitor is an app for [Alliance Auth](https://gitlab.com/allianceauth/allianceauth), the popular community platform for managing EVE Online groups. You need a running Alliance Auth installation to use it.

## Installation

### Step 1 - Install app

Make sure you are in the virtual environment (venv) of your Alliance Auth installation. Then install the newest release from PyPI:

```bash
pip install aa-package-monitor
```

### Step 2 - Configure settings

Add `'package_monitor'` to `INSTALLED_APPS`.

Add the following lines to your `local.py` to enable regular checking for updates:

```python
CELERYBEAT_SCHEDULE["package_monitor_update_distributions"] = {
    "task": "package_monitor.tasks.update_distributions",
    "schedule": 3600,  # 1 hour
}
```

Finally, please also take a moment to consider how often you want to receive update notifications. The default is immediate, but you can also choose to receive notifications on a schedule, e.g. only once per day or once per week. You can also choose to get repeated notifications about the same updates, like a reminder. For more details please see [Settings](#settings).

### Step 3 - Finalize installation

Run migrations & copy static files:

```bash
python manage.py migrate
python manage.py collectstatic
```

Restart your supervisor services for Auth.

### Step 4 - Initial data load

Last, but not least perform an initial data load of all distribution packages by running the following command:

```bash
python manage.py packagemonitorcli refresh
```

## Updating

```bash
pip install -U aa-package-monitor

python manage.py collectstatic

python manage.py migrate
```

Finally restart your AA supervisor services.

## User Guide

This section explains how to use the app.

### Terminology

To avoid any confusion here are our definitions of some important terms:

- **App**: A Django application. An app is always part of a distribution package.
- **Distribution package**: A Python package that can be installed via pip or setuptools. Distribution packages can contain several apps.
- **Requirement**: A condition that distribution packages can define to specify dependencies to environments or other distribution packages with specific versions. For example the distribution package django-eveuniverse can have the requirement `"django-esi>=2.0"`, which means it requires the package django-esi in at least version 2.0.

### Operation modes

You can run Package Monitor in one of two modes:

- Keep everything updated
- Keep apps and selected distribution packages updated

#### Keep everything updated

In this mode Package Monitor will monitor all installed distribution packages and inform you about updates to any of them.

This is the default operation mode.

#### Keep apps and selected distribution packages updated

In this mode Package Monitor will monitor only those distribution packages that contain actually installed Django apps and inform you about updates to any of your apps. Other installed distribution packages will not be shown.

To activate this mode set `PACKAGE_MONITOR_SHOW_ALL_PACKAGES` to `False` in your local settings.

You can also add some additional distributions to be monitored. For example you might want to add celery.

See also [Settings](#settings) for an overview of all settings.

### Latest version

Package Monitor will automatically determine a latest version for a distribution package from PyPI. Note that this can differ from the latest version shown on PyPI, because of additional considerations:

First, Package Monitor will take into account all requirements of all installed distribution packages. For example if Alliance Auth has the requirement "Django<5", then it will only show Django 4.x as latest, since Django 5.x would not fulfill the requirement set by Alliance Auth.

Second, Package Monitor will in general ignore pre-releases and consider stable releases for updates only. The only exception is if the current package also is a pre-release. For example you may have Black installed as beta release, therefore the app will also suggest newer beta releases.

## Settings

Here is a list of available settings for this app. They can be configured by adding them to your AA settings file (`local.py`).

Note that all settings are optional and the app will use the documented default settings if they are not used.

Name|Description|Default
--|--|--
`PACKAGE_MONITOR_CUSTOM_REQUIREMENTS`|List of custom requirements that all potential updates are checked against. Example: ["gunicorn<20"]|`[]`
`PACKAGE_MONITOR_EXCLUDE_PACKAGES`|Names of distribution packages to be excluded.|`[]`
`PACKAGE_MONITOR_INCLUDE_PACKAGES`|Names of additional distribution packages to be monitored.|`[]`
`PACKAGE_MONITOR_NOTIFICATIONS_ENABLED`|Whether to notify when an update is available for a currently installed distribution package.|`False`
`PACKAGE_MONITOR_NOTIFICATIONS_MAX_DELAY`|Maximum delay in seconds between the scheduled event for firing a notification and the time the notification is issued.  This value should be synchronized with the timing of the recurring task.|`5400`
`PACKAGE_MONITOR_NOTIFICATIONS_REPEAT`|Whether to repeat notifying about the same updates.|`False`
`PACKAGE_MONITOR_NOTIFICATIONS_SCHEDULE`|When to send notifications about updates. If not set, update notifications can be send every time the regular task runs.  The schedule can be defined in natural language. Examples: "every day at 10:00", "every saturday at 18:00", "every first saturday every month at 15:00". For more information about the syntax please see: [recurrent package](https://github.com/kvh/recurrent)|``
`PACKAGE_MONITOR_PROTECTED_PACKAGES`|Names of protected packages.  Updates can include requirements for updating other packages, which can potentially break the current AA installation.  For example: You have Django 4.2 installed and an update to a package requires Django 5 or higher. Then installing that package may break your installation.  When enabled Package Monitor will not show updates, which would cause an indirect update of a protected package.  And empty list disables this feature.|`['allianceauth', 'django']`
`PACKAGE_MONITOR_SHOW_ALL_PACKAGES`|Whether to show all distribution packages, as opposed to only showing packages that contain Django apps.|`True`
`PACKAGE_MONITOR_SHOW_EDITABLE_PACKAGES`|Whether to show distribution packages installed as editable.  Since version information about editable packages is often outdated, this type of packages are not shown by default.|`False`

## Permissions

This is an overview of all permissions used by this app. Note that all permissions are in the "general" section.

Name | Purpose | Code
-- | -- | --
Can access this app and view | User can access the app and also request updates to the list of distribution packages | `general.basic_access`

## CLI Tool

Package Monitor also comes with a CLI tool which provides all key features through a CLI interface. You can refresh packages, check which packages are outdated and generate the parameters for installing all outdated packages.

For example for directly installing all outdated packages you can run:

```sh
pip install $(python manage.py packagemonitorcli install)
```

Here is an overview of all commands:

- `dump`: Dump a list of all installed distribution packages and current import paths to stdout
- `install`: Print parameters for installing outdated packages for usage with `pip install`
- `outdated`: Show outdated distribution packages
- `refresh`: Refresh list of distribution packages
- `version`: Show version of the Package Monitor app

For more information please run:

```sh
python manage.py packagemonitorcli -h
```

## Related apps

These apps work well together with Package Monitor:

- [Discord Notify](https://github.com/AllianceAuth-Apps/aa-discordnotify): Forward update notifications to admins on Discord as DMs
- [Task Monitor](https://github.com/AllianceAuth-Apps/aa-taskmonitor): Monitor Celery tasks of your Alliance Auth installation

## Support & Contribution

For bugs and feature requests, please open an [issue](https://github.com/AllianceAuth-Apps/aa-package-monitor/issues). For questions, join our [Discord](https://discord.gg/zmh52wnfvM) server.

Contributions are welcome! Please discuss your idea on Discord first.
