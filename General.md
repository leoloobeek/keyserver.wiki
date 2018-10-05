After you have started a server and configured some keys, there's lots of control from the main menu. The main menu options worth digging into are:

* `alert` and `noalert` control alerting for a key. You must have set required options in the `alert.config` file for this to function appropriately
* `on <keyname>` or `off <keyname>` manually affects the status of a key. Key constraints **do** affect the manual key status selected
* `disable <keyname>` forces a key to be off, even if a constraint says otherwise
* `status` shows the information for all servers and keys, `info <keyname>` retrieves further information about a key

There are more options, `help` can show the rest of the possible commands in the main menu.