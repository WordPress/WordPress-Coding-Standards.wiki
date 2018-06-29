If you use the `WordPress` or `WordPress-VIP` standards, then the following code:

~~~php
if ( isset( $_GET['post'] ) && $_GET['post'] == get_option( 'page_on_front' ) ) {
~~~

...will give the following issues:

~~~

FILE: .../foobar.php
--------------------------------------------------------------------------------
FOUND 1 ERROR(S) AND 2 WARNING(S) AFFECTING 1 LINE(S)
--------------------------------------------------------------------------------
 2 | WARNING | Detected access of super global var $_GET, probably need
   |         | manual inspection. (WordPress.VIP.SuperGlobalInputUsage.)
 2 | WARNING | Detected access of super global var $_GET, probably need
   |         | manual inspection. (WordPress.VIP.SuperGlobalInputUsage.)
 2 | ERROR   | Detected usage of a non-sanitized input variable: $_GET
   |         | (WordPress.Security.ValidatedSanitizedInput.)
--------------------------------------------------------------------------------
~~~

The last error is that the value in the `$_GET` superglobal array was not sanitized, and is easy to fix (here, with `absint()`):

~~~php
if ( isset( $_GET['post'] ) && absint( $_GET['post'] ) == get_option( 'page_on_front' ) ) {
~~~

Note that the `$_GET` usage inside the `isset()` is already excluded from the sanitization check.

The two warnings are produced by [SuperGlobalInputUsageSniff](https://github.com/WordPress-Coding-Standards/WordPress-Coding-Standards/blob/master/WordPress/Sniffs/VIP/SuperGlobalInputUsageSniff.php). This basically flags every occurrence of a superglobal, every time you run the request. To avoid these warnings, once the code has been checked, you can add a `// Input var okay.` (**note** the spelling of `okay`) comment to the end of the line where the superglobal is referenced.

~~~php
if ( isset( $_GET['post'] ) && absint( $_GET['post'] ) == get_option( 'page_on_front' ) ) { // Input var okay.
~~~

This string is case-insensitive, and can be prefixed or suffixed. It **must** be a `//` line comment and not a `/* ... */` block comment. It **must** be at the end of the line, and not the line after.

If you really don't want to use this sniff, you can disable it entirely by excluding it in your [custom ruleset](https://github.com/squizlabs/PHP_CodeSniffer/wiki/Annotated-ruleset.xml):

```xml
<?xml version="1.0"?>
<ruleset name="Custom">
	<description>My custom ruleset</description>

	<rule ref="WordPress">
		<exclude name="WordPress.VIP.SuperGlobalInputUsage" />
	</rule>
</ruleset>
```

You can tell PHPCS to use your custom standard using the `--standard=/path/to/custom/ruleset.xml` or by putting the `ruleset.xml` file in the root of your project.