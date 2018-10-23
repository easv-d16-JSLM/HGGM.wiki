 # HeadingHardcoreGamingGroupManager

is HR self hosted tool for big and/or complex clans, guilds, units, generally groups of people gaming on a more organized level.

- stores information about members, processes new recruits
- provides a place for members to interact with leaders and organizers of gaming events
- delivers information and calls to actions to members
- tracks members status, history with group, qualification
- embeds self-hosted web application the group uses

## Features

 - OpenID, OAuth
 - LDAP, etc. identity provider (server)
 - *User profile
	 - *qualifications
	   - if user has a qualification
	   - if user is elligable to award qualification to other users
	   - who awarded user a qualification
	 - *roles
	 - dates (sign up)
         - audit log (role membership)
 - *permissions
	 - customizable groups have customizable permissions, users are added to groups
 - *user management
	 - change info
	 - kick etc
 - *recruitment
	 - user flow after applying (use case diagram)
	 - recruit registers, applies for membership, coordinates with recruiter, passes interview, gets elevated to FNG
 - *Embeded apps
	 - ***Discourse**
	 - owncloud
	 - BookStack
	 - add other generic iframes
 - Teamspeak
	 - add groups on TS based on those in HGGM (server groups, cahnnels groups)
	 - TS query
 - *Events
	 - announcing events
		 - propose events
		 - approve events
		 - calendar
		 - notifications for members
	 - Sign-up
		 - simple
			 - will attend, will not attend
		 - *slot in position slots
			 - on event creation create slotting table
			 - slots have
				 - restrictions
					 - status
					 - qualification
					 - time (relative or absolute)
					 - by other designated being filled
					 - attendance
				 - option to slot out
					 - allowed or not
					 - restricted by time
				 - *queue
					 - slot on already filled positions
				 - creature comforts in designing sign-up slot tables
	 - Attendance
		 - stats
		 - options to use the value to restrict privileges
 - Donations
 - Custom theme
 - Notifications