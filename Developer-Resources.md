## Resources
* [Building a CalDAV client](http://sabre.io/dav/building-a-caldav-client/)
* [jsical reference](http://mozilla-comm.github.io/ical.js/api/index.html)
* [CalConnect](https://www.calconnect.org) [resources list](https://www.calconnect.org/resources/getting-started/caldav-and-carddav)
* [CalConnect glossary](https://www.calconnect.org/resources/glossary)

## RFCs
*(Support means support at the server level, not that we have all the features in the Calendar app or the groupware settings)*

### General RFCs
* ✅ [Internet Calendaring and Scheduling Core Object Specification (iCalendar) (*RFC 5545*)](https://tools.ietf.org/html/rfc5545) (previously [RFC 2445](https://datatracker.ietf.org/doc/html/rfc2445))
* ✅ [Calendaring Extensions to WebDAV (CalDAV) (*RFC 4791*)](https://tools.ietf.org/html/rfc4791)
* ✅ [New Properties for iCalendar (*RFC 7986*)](https://www.rfc-editor.org/rfc/rfc7986.html)
* ✅ [Parameter Value Encoding in iCalendar and vCard (*RFC 6868*)](https://www.rfc-editor.org/rfc/rfc6868)

### Specific features
* ✅ [iCalendar Transport-Independent Interoperability Protocol (iTIP) (*RFC 5546*)](https://www.rfc-editor.org/rfc/rfc5546)
* ✅ [iCalendar Message-Based Interoperability Protocol (iMIP) (*RFC 6047*)](https://datatracker.ietf.org/doc/html/rfc6047)
* ✅ [CalDAV Scheduling (*RFC 6638*)](https://tools.ietf.org/html/rfc6638)
* ✅ [Calendaring Extensions to WebDAV (CalDAV): Time Zones by Reference (*RFC 7809*)](https://www.rfc-editor.org/rfc/rfc7809)
* ✅ [Calendar Availability (*RFC 7953*)](https://www.rfc-editor.org/rfc/rfc7953)

### Recent RFCs
* ❌ [Calendaring Extensions to WebDAV (CalDAV): Managed Attachments (*RFC 8607*)](https://www.rfc-editor.org/rfc/rfc8607.html)
* ❌ [Event Publishing Extensions to iCalendar (*RFC 9073*)](https://www.rfc-editor.org/rfc/rfc9073.html)
* ❌ ["VALARM" Extensions for iCalendar (*RFC 9074*)](https://www.rfc-editor.org/rfc/rfc9074.html)
* ❌ [Support for iCalendar Relationships (*RFC 9253*)](https://www.rfc-editor.org/rfc/rfc9253.html)

### Upcoming Drafts
* [JSCalendar: Converting from and to iCalendar (*draft-ietf-calext-jscalendar-icalendar*)](https://www.ietf.org/archive/id/draft-ietf-calext-jscalendar-icalendar-07.html)
* [Calendar subscription upgrades (*draft-ietf-calext-subscription-upgrade*)](https://www.ietf.org/archive/id/draft-ietf-calext-subscription-upgrade-08.html)
* [VPOLL: Consensus Scheduling Component for iCalendar (*draft-ietf-calext-vpoll*)](https://www.ietf.org/archive/id/draft-ietf-calext-vpoll-04.html)

### Abandonned drafts
* [Support for Series in iCalendar (*draft-ietf-calext-icalendar-series*)](https://www.ietf.org/archive/id/draft-ietf-calext-icalendar-series-03.html)
* [Task Extensions to iCalendar (*draft-apthorp-ical-tasks*)](https://www.ietf.org/archive/id/draft-apthorp-ical-tasks-02.html)
* [Serverside Subscriptions (*draft-ietf-calext-serverside-subscriptions-02*)](https://www.ietf.org/archive/id/draft-ietf-calext-serverside-subscriptions-02.html)

### Non-standard
* ❌ [CalDAV: Calendar User Notifications](https://trac.calendarserver.org/browser/CalendarServer/trunk/doc/Extensions/caldav-notifications.txt?order=name)
* ✅ [Shared and Published Calendars in CalDAV](https://trac.calendarserver.org/browser/CalendarServer/trunk/doc/Extensions/caldav-sharing.txt)
  Support from Sabre is based on [an old abandoned draft](https://datatracker.ietf.org/doc/html/draft-pot-caldav-sharing-01) (`draft-pot-caldav-sharing-01
`)
* ✅ [Calendar User Proxy Functionality in CalDAV](https://github.com/apple/ccs-calendarserver/blob/master/doc/Extensions/caldav-proxy.txt)
* Apple has some more non-standard extensions in https://github.com/apple/ccs-calendarserver/tree/master/doc/Extensions
* Nextcloud's own specific properties https://github.com/nextcloud/calendar/wiki/Nextcloud-specific-properties