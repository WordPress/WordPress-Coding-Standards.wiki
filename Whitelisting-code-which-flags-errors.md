Sometimes, a block of code will be flagged by WPCS with an error which you wish to ignore. An example of this could be a variable which is sanitised or escaped elsewhere before being used or output.

PHPCS lets you whitelist given errors for a line or block of code.

>Example: `// phpcs:ignore WordPress.Security.EscapeOutput`.

Note that WPCS had native whitelist comments like below:

```
// Input var okay.
or
// WPCS: Input var okay.
```

These have been deprecated in WPCS 2.0.0 and will be removed in WPCS 3.0.0. The PHPCS format (`// phpcs:ignore`) is the preferred format.

## Example

The last line in the following block of code is safe, but will normally be flagged by WPCS for not being escaped on output.

```php
function some_html() {
    return '<strong>bar</strong>';
}

$foo = some_html();

echo $foo; // phpcs:ignore WordPress.Security.EscapeOutput.OutputNotEscaped
```

A specially formatted inline comment has been appended to the line, stating that the line should be ignored by PHPCS. When this comment is in place, the error to which it refers will be ignored by WPCS.

Multiple flags can be combined in one comment like this:

```php
function some_html() {
    return '<strong>bar</strong>';
}

$foo = some_html();

echo $foo; // phpcs:ignore WordPress.Security.EscapeOutput.OutputNotEscaped,Generic.Files.EndFileNewline.NotFound
```


## Available flags for whitelists

The below WPCS native comment flags should be considered **deprecated**, in favour of the PHPCS whitelist annotation format.

### Escaping / XSS
_WPCS 2013-06-11 +_

`// WPCS: XSS ok.`

(Equivalent to `// phpcs:ignore WordPress.Security.EscapeOutput.OutputNotEscaped`)

### Sanitization
_WPCS 0.4.0+_

`// WPCS: sanitization ok.`

(Equivalent to `// phpcs:ignore WordPress.Security.ValidatedSanitizedInput.InputNotSanitized`)

### Nonce verification / CSRF
_WPCS 0.5.0+_

`// WPCS: CSRF ok.`

(Equivalent to `// phpcs:ignore WordPress.Security.NonceVerification`)

### Loose comparison
_WPCS 0.4.0+_

`// WPCS: loose comparison ok.`

### Overriding WordPress globals
_WPCS 0.3.0+_

`// WPCS: override ok.`

### Unprepared SQL
_WPCS 0.8.0+_

`// WPCS: unprepared SQL ok.`

Tip: before whitelisting a query, if you are passing user-supplied data through `$wpdb->prepare()` as part of the `$query` parameter, even if that data is properly escaped, you also need to check that it is does not make the query vulnerable to [`sprintf()`-related SQLi attacks](https://blog.sucuri.net/2017/02/sql-injection-vulnerability-nextgen-gallery-wordpress.html).

(Equivalent to `// phpcs:ignore WordPress.DB.PreparedSQL.NotPrepared`)

### Use of superglobal
_WPCS 0.3.0+_

`// WPCS: input var ok.`

### Direct database query*
_WPCS 0.3.0+_

`// WPCS: db call ok.`

### Database query without caching*
_WPCS 0.3.0+_

`// WPCS: cache ok.`

(Equivalent to `// phpcs:ignore WordPress.DB.DirectDatabaseQuery.NoCaching`)

### Slow (taxonomy) queries
_WPCS 0.12.0+_

`// WPCS: slow query ok.`

This flag was originally called `tax_query` and introduced in WPCS 0.10.0.
The `tax_query` whitelist flag has been deprecated as of WPCS 0.12.0 and is superseded by the `slow query` flag.

### Non-prefixed function/class/variable/constant in the global namespace
_WPCS 0.12.0+_

`// WPCS: prefix ok.`

(Equivalent to `// phpcs:ignore WordPress.NamingConventions.PrefixAllGlobals`)

### WordPress spelling
_WPCS 0.12.0+_

`// WPCS: spelling ok.`

### Precision alignment
_WPCS 0.14.0+_

`// WPCS: precision alignment ok.`

### PreparedSQL placeholders vs replacements
_WPCS 0.14.0+_

`// WPCS: PreparedSQLPlaceholders replacement count ok.`

(Equivalent to `// phpcs:ignore WordPress.DB.PreparedSQLPlaceholders.UnfinishedPrepare`)

## When to Use

These flags are provided for convenience, but using them should generally be avoided. Most of the time you can fix the error by either refactoring your code or by updating the configuration of WPCS.

Using our example above, ideally, we might refactor the code to be something like this:

```php
function some_html() {
    echo '<strong>bar</strong>';
}
```

This not only pleases WPCS, but it also makes it easier for you to see that the output is safe when reviewing the code.

Another possibility would be a less drastic refactoring of the code, in combination with an improved configuration for WPCS. If the `some_html()` function's return value is always escaped, we could add it to the list of auto-escaped functions by adding this in our XML config file:

```xml
<rule ref="WordPress.Security.EscapeOutput">
	<properties>
		<property name="customAutoEscapedFunctions" type="array">
			<element value="some_html"/>
		</property>
	</properties>
</rule>
```

Then, if we refactored the code like this, WPCS would know that the value was escaped, and would automatically suppress the error:

```php
function some_html() {
    return '<strong>bar</strong>';
}

echo some_html();
```

There are cases where refactoring is impractical or impossible, but usually, you can avoid littering your code with these flags by doing just a very little work. That way, you not only shut up WPCS, you also improve your code in the process!

---
\* For historical reasons, the `cache` and `db call` flags cannot currently be used together like this as the other flags can: `cache, db call ok.` Instead, they have to be used together like this: `cache ok, db call ok.` (each must be immediately followed by `ok`). They also behave slightly different than other flags when used in multi-line statements: other flags need to come at the end of the first line of the statement, while these two are required to come after the `;` on the last line instead.