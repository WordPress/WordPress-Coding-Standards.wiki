
If you are a theme/plugin developer using XAMPP and Eclipse for development, these are the steps that will work for you to use the WordPress Coding Standards:

**Step 1)** 

First install CodeSniffer using these exact steps:

http://subharanjan.com/setup-php-codesniffer-along-wordpress-coding-standards-windows-xampp/

(do not install CodeSniffer via composer, via composer it will fail, because the XAMPP folder after setup, already contains a CodeSniffer sub-package (folder inside it), so you will end up with two versions of CodeSniffer):

**Step 2)** 

Then, since the most used code sniffer plugin for Eclipse is not updated yet ( http://phpsrc.org/ ) and includes an OLD CodeSniffer version, which will not work with these WordPress Coding Standards, you'll have to install this Eclipse plugin instead, which is very intuitive to use: 

https://github.com/Webaib/net.overscale.eclipse.pti.tool.codesniffer

**Step 3)**

In Eclipse. go to Window -> Preferences -> PHP Tools -> PHP CodeSniffer and set up it like this:

![setup eclipse plugin](http://hevada.com/images/github_wpcs.jpg)

**Step 4)**

To view the output of WordPress Coding Standards, enable from Eclipse menu: Project - Build Automatically, then open from Eclipse menu: Window -> Show view -> Problems. Wait for the build to complete and all the coding problems will appear in the Problems view.

**Notes:**

- This was the only way to make WPCS, XAMPP, ECLIPSE work together (with their latest versions)

- Please note that XAMPP includes an old version of CodeSniffer too (even the XAMPP latest stable version 7.1.11 ), so you have to make sure that in c:\xampp\php\pear\PHP\CodeSniffer\src\ you have the latest version of CodeSniffer. If you don't have there the latest version, copy it manually from: https://github.com/squizlabs/PHP_CodeSniffer
