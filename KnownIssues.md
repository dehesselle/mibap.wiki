# known issues

- If you're logged in to the desktop when building the toolset, you may get multiple popups asking to install Java, which you can safely decline. They're triggered by at least `gettext` and `cmake` checking for the presence of Java during their configuration stages.
