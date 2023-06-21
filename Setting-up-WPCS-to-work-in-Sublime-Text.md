## Functioning in 2023

As of writing this, the only working approach is [this](https://github.com/WordPress/WordPress-Coding-Standards/issues/2001), which uses `sublime-phpcs`. The article linked has a full, step by step instruction with possible issue resolutions as well.

## sublime-phpcs package
Install the [_sublime-phpcs_ package](https://github.com/benmatselby/sublime-phpcs), then use the "Switch coding standard" command in the Command Palette to switch between coding standards.

## SublimeLinter-phpcs
_sublime-phpcs_ is insanely powerful, but if you'd prefer automatic linting, [_SublimeLinter-phpcs_](https://github.com/SublimeLinter/SublimeLinter-phpcs/) can do that.

- Install PHP Sniffer and WordPress Coding Standards per the [installation instructions in the readme](https://github.com/WordPress-Coding-Standards/WordPress-Coding-Standards/blob/develop/README.md#installation).
- Use [Package Control](https://packagecontrol.io/) to search for and install [SublimeLinter](http://www.sublimelinter.com) then [SublimeLinter-phpcs](https://github.com/SublimeLinter/SublimeLinter-phpcs/).
- From the command palette, select `Preferences: SublimeLinter Settings - User` and change `user.linters.phpcs.standard` to the phpcs standard of your choice (e.g. `WordPress`, etc.).
- If setting `standard` doesn't work, try setting `user.linters.phpcs.args` to `"--standard=WordPress-Core"`
- You can also specify the standard to: `"standard": "$folder/phpcs.xml.dist"`. That way the linter will check the root folder of your project for a `phpcs.xml.dist` file and read the location and usage of a standard from the file. This is useful if you are using custom ruleset.

![SublimeLinter-phpcs user settings](https://cloud.githubusercontent.com/assets/224636/12946250/068776ba-cfc1-11e5-816b-109e4e32d21b.png)

- You can specify multiple standards, show violation codes, include runtime args for something like PHPCompatibility, and choose which directories to ignore:

```json
// SublimeLinter Settings - User
{
    "linters": {
        "phpcs": {
            "args": "--standard=WordPress-Extra,WordPress-Docs,PHPCompatibilityWP --runtime-set testVersion 7.2- -s",
            "excludes": "vendor/"
        }
    }
}
```

- You may need to restart Sublime for these settings to take effect. Error messages appear in the bottom of the editor.

![SublimeLinter-phpcs linting](https://cloud.githubusercontent.com/assets/224636/12946326/75986c3a-cfc1-11e5-8537-1243554bbab6.png)

![SublimeLinter-phpcs error](https://cloud.githubusercontent.com/assets/224636/12946335/8bee5a30-cfc1-11e5-8b5f-b10e8e4a4909.png)

You can also choose to Show All Errors (from the Command Pallette) - when you select a line, the list scrolls to the correct line:

![Screenshot showing all errors in Sublime Text 3](https://user-images.githubusercontent.com/88371/63786688-6aba2f80-c8ea-11e9-84b6-44ba7655f57e.png)
