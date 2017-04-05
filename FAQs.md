> Why can't I change the name or color of a shared calendar?

This is currently not possible, but was fixed for Nextcloud 12. 
Please check [server#1463](https://github.com/nextcloud/server/issues/1463) for the progress.

> Why does Nextcloud not send out email reminders?

Nextcloud's integrated CalDAV server does currently not support sending out emails for reminders.
This feature is currently being implemented. See [server#3044](https://github.com/nextcloud/server/pull/3044)

> Is it possible to share calendars publicly?

Yes, please update to Nextcloud 11.

> Why can't I see the share icon in the left sidebar?

You most likely use an ad-blocker that causes this trouble. Please disable it for Nextcloud.

Other things:
- Please note that **mod_security** is known to cause issues. Please disable it.