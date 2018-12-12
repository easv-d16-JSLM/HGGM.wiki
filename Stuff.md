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
         - text field that all of members can see and user can edit[NEW]
         - text field only officers can see and edit (internal notes)[NEW]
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
	 - **Discourse** *
	 - nextcloud
         - Wekan (or similar Kanban / trello like thing)
	 - BookStack
         - PhotoLibrary (ie lychee)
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
## Additional
* Attendance
After the event mark who has actually attended it provide data about that to officers. Marking as in, someone will actually tick checkboxes to confirm that the user attended One addition to the attendance feature, there should be an option to mark events (right now we have official and unofficial events) if the attendance is mandatory or not (and that should be taken into account with stats) also overall attendance should be usable as a sign up restriction (only allow members with x% or more to sign up), or some kind of priority sign-up (we used to open sign ups for members with good attendance a few hours sooners, so the can snach the best spots).
*  I would need the app with czech localization. (I will create a translation myself, but will nedd a framework for it)
As far as I am concerned it could just be a drop-in string table. If you want somehting advanced feel free.(edited)
* Our unit is divided into segments for managing the "out of game" issues and kinda policing and supporting members (each member is assigned to a segment and each segment has a leader, and officers responsible for members in that segment). It might not really need any implementation (I am thinking just use qualifications as tags or something) but if you can think of designing generic and elegant solution...