Let's say you had a simple `phpcs.xml.dist` file in your project, and only wanted to test one sniff:

```xml
<?xml version="1.0"?>
<ruleset name="MyProject">
	<description>The code standard for my project.</description>
	<file>.</file>
	<exclude-pattern>vendor/*</exclude-pattern>
	<arg name="extensions" value="php"/>
	<rule ref="WordPress.Arrays.ArrayKeySpacingRestrictions"/>
</ruleset>
```

If you run this using PHP_CodeSniffer 3.*, you'll get a PHP Fatal Error:
> PHP Fatal error:  Interface 'PHP_CodeSniffer_Sniff' not found in /_path_/_to_/vendor/wp-coding-standards/wpcs/WordPress/Sniff.php on line 36

The reason is that the `PHP_CodeSniffer_Sniff` interface is actually aliased in [`WordPress/PHPCSAliases.php`](https://github.com/WordPress-Coding-Standards/WordPress-Coding-Standards/blob/develop/WordPress/PHPCSAliases.php), so that WPCS will work with both PHPCS 2.* and 3.* (when it changed to using namespaces).

However, that `PHPCSAliases.php` file is only [autoloaded](https://github.com/WordPress-Coding-Standards/WordPress-Coding-Standards/blob/fefcca06816e095e1b71cfbbd3e8efc03c5f90e9/WordPress/ruleset.xml#L5) when the full `<rule ref="WordPress"/>` ruleset is called.

There are at least a couple of ways to solve this, but one is considerably cleaner.

## Solution 1 (Recommended)
Add an `autoload` path to your project's `phpcs.xml.dist`:

```xml
<?xml version="1.0"?>
<ruleset name="MyProject">
	<description>The code standard for my project.</description>
	<file>.</file>
	<exclude-pattern>vendor/*</exclude-pattern>
	<arg name="extensions" value="php"/>
	<autoload>./vendor/wp-coding-standards/wpcs/WordPress/PHPCSAliases.php</autoload>
	<rule ref="WordPress.Arrays.ArrayKeySpacingRestrictions"/>
</ruleset>
```

## Solution 2
Add the whole `WordPress` ruleset, and then exclude the sub-rules you don't need.

```xml
<?xml version="1.0"?>
<ruleset name="MyProject">
	<description>The code standard for my project.</description>
	<file>.</file>
	<exclude-pattern>vendor/*</exclude-pattern>
	<arg name="extensions" value="php"/>
	<rule ref="WordPress">
		<exclude name="WordPress-Core"/>
		<exclude name="WordPress-Docs"/>
		<exclude name="WordPress-Extra"/>
		<exclude name="WordPress-VIP"/>
	</rule>
	<rule ref="WordPress.Arrays.ArrayKeySpacingRestrictions"/>
</ruleset>
```
