<div align="center">

# 🩺 AA Memberaudit Dashboard

**Dashboard widget for [Alliance Auth](https://gitlab.com/allianceauth/allianceauth) and [Member Audit](https://gitlab.com/ErikKalkoken/aa-memberaudit).**
Members see right on the dashboard which of their characters are not registered in Member Audit or failed their last update.

[![Release](https://img.shields.io/pypi/v/aa-memberaudit-dashboard?label=release)](https://pypi.org/project/aa-memberaudit-dashboard/)
[![Python](https://img.shields.io/pypi/pyversions/aa-memberaudit-dashboard)](https://pypi.org/project/aa-memberaudit-dashboard/)
[![Django](https://img.shields.io/pypi/frameworkversions/django/aa-memberaudit-dashboard.svg?label=django)](https://pypi.org/project/aa-memberaudit-dashboard/)
[![License](https://img.shields.io/github/license/geuthur/aa-memberaudit-dashboard)](LICENSE)
<br>
[![Checks](https://github.com/Geuthur/aa-memberaudit-dashboard/actions/workflows/autotester.yml/badge.svg)](https://github.com/Geuthur/aa-memberaudit-dashboard/actions/workflows/autotester.yml)
[![codecov](https://codecov.io/gh/Geuthur/aa-memberaudit-dashboard/graph/badge.svg?token=B3BSovXASa)](https://codecov.io/gh/Geuthur/aa-memberaudit-dashboard)
[![pre-commit.ci status](https://results.pre-commit.ci/badge/github/Geuthur/aa-memberaudit-dashboard/master.svg)](https://results.pre-commit.ci/latest/github/Geuthur/aa-memberaudit-dashboard/master)
[![Translation status](https://weblate.geuthur.de/widget/allianceauth/aa-memberaudit-dashboard/svg-badge.svg)](https://weblate.geuthur.de/engage/allianceauth/)

[Features](#-features) · [Installation](#-installation) · [Permissions](#-permissions) · [Updating](#-updating) · [Translations](#-translations)

![Dashboard widget](https://github.com/Geuthur/aa-memberaudit-dashboard/assets/761682/4fe45fc5-c260-4c9e-bc7a-29a6c9e8cdd1)

</div>

______________________________________________________________________

## ✨ Features

|     | Check             | What you get                                                                                                       |
| :-: | :---------------- | :----------------------------------------------------------------------------------------------------------------- |
| ❌  | **Registration**  | Lists every character of the user that is not registered in Member Audit, with a link to the Member Audit launcher |
| ⚠️  | **Update issues** | Lists registered characters whose last Member Audit update failed, with the hint to re-register the character      |
| ✅  | **All good**      | Shows a confirmation when every character is registered and no update issue is found                               |
| 🌍  | **Translations**  | Translated into several languages via Weblate                                                                      |

The widget only shows the characters of the logged-in user.

## 📦 Installation

> [!IMPORTANT]
> **Requirements:** Alliance Auth **5.2** or newer, Python 3.12 to 3.14 and [Member Audit](https://gitlab.com/ErikKalkoken/aa-memberaudit) (`aa-memberaudit`), which is installed as a dependency.
> Member Audit has to be set up already.

### 1. Install the package

Activate the virtual environment of your Alliance Auth, then:

```shell
pip install aa-memberaudit-dashboard
```

### 2. Add the app to `local.py`

```python
INSTALLED_APPS += [
    "memberaudit",  # skip if already installed
    "madashboard",
]
```

The app has no scheduled tasks and no settings.

### 3. Migrate and collect static files

```shell
python manage.py migrate
python manage.py collectstatic --noinput
```

### 4. Restart Alliance Auth

Restart your supervisor services (or containers) so the new app is loaded.

### 5. Give permissions

The widget appears on the dashboard for users who have the Member Audit permission `memberaudit.basic_access` (see [Permissions](#-permissions)).

## 🔐 Permissions

AA Memberaudit Dashboard defines no permissions of its own.

| Permission                 | Who should get it | Grants                                                       |
| :------------------------- | :---------------- | :----------------------------------------------------------- |
| `memberaudit.basic_access` | All members       | See the widget on the dashboard (permission of Member Audit) |

## 🔄 Updating

```shell
pip install -U aa-memberaudit-dashboard
python manage.py migrate
python manage.py collectstatic --noinput
```

Then restart Alliance Auth. Check the [CHANGELOG](CHANGELOG.md) for breaking changes first.

## 🌍 Translations

[![Translations](https://weblate.geuthur.de/widget/allianceauth/aa-memberaudit-dashboard/multi-auto.svg)](https://weblate.geuthur.de/engage/allianceauth/)

Help translate AA Memberaudit Dashboard into your language on [Weblate](https://weblate.geuthur.de/engage/allianceauth/).

## 🤝 Contributing

Bug reports and ideas are welcome in the [issues](https://github.com/Geuthur/aa-memberaudit-dashboard/issues). Before a pull request, please read the [contribution guidelines](CONTRIBUTING.md).

If you like the app, you can support it here:

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/W7W810Q5J4)
