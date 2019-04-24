prepare environment:
- If it's your first time do so, install python packages by `pip install -r tools/l10n/android2po/requirements.txt`
- Fork `https://github.com/mozilla-l10n/zerda-android-l10n/` to your Github account(e.g. `https://github.com/your_account/zerda-android-l10n/ `
- Fork Lite
- `cd l10n-repo`
- `git remote add yourRemoteNameForL10n https://github.com/your_account/zerda-android-l10n/`

routine:
- merge string pull request. [example](https://github.com/mozilla-tw/FirefoxLite/pull/3405)
- in project root, run `git checkout master && git pull`
- run [python ./tools/l10n/check_translations.py](https://github.com/mozilla-tw/FirefoxLite/blob/master/tools/l10n/check_translations.py) 
- run [./tools/l10n/export-strings.sh](https://github.com/mozilla-tw/FirefoxLite/blob/master/tools/l10n/export-strings.sh)
- 'cd l10n-repo'
- 'git push yourRemoteNameForL10n'
- create a pull request [example](https://github.com/mozilla-l10n/zerda-android-l10n/pull/39)
