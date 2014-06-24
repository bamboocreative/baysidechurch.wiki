WP Multisite
BaysideOnline 4.0 runs off of Wordpress Multisite(http://codex.wordpress.org/Create_A_Network).

There are 2 kinds of Admins within multisite 
* **SuperAdmins**: Full access to wordpress. For developers, IT, main Communications employees, etc.
* **Admins**: Full access to campus sites for Campus admins and campus content managers.

Each campus is another "site" within the wordpress multisite network, therefore each campus consist of completely separate data. 

_Note: For developers, all code is shared between the sites, but with separate tables in the mySQL database._

**This means, at this time, content cannot be shared between campuses.**

_Note: Media & Devotionals are all managed under the "Bayside Church" campus, only accessible to SuperAdmins. For users who have already reached a campus, a cookie will be placed on their machine, so when they navigate to "Media" or "Devotionals", their home campus header and footer are automatically pulled in._