#summary Quoddy Development Roadmap

= Introduction =

For background on the versioning scheme and development process, see: [http://code.google.com/p/fogcutter/wiki/DevelopmentProcess]


= Details =

=== TPR1 ===

*Current Release*

Tasks completed for TPR1:
  
  * <strike>[http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=74 Bug #74 - Implement access control]</strike> - *FIXED*
  * <strike>[http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=86 Bug #86 - Add support for indexing and searching on comments]</strike> -- *FIXED*
  * <strike>[http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=93 Bug #93 - Exception when posting to a Group]</strike> -- *FIXED*
  * <strike>[http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=41 Bug #41 - Implement Groups support]</strike> -- *FIXED*
  * <strike>[http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=92 Bug #92 - make the Quoddy logo a clickable link everywhere]</strike> -- *FIXED*
  * <strike>[http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=88 Bug #88 - Add support for RSS Feed Subscriptions]</strike> - *FIXED*
  * <strike>[http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=85 Bug #85 - Add comments support for all stream entity types]</strike> -- *FIXED*
  * <strike>[http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=79 Bug #79 - Move the "Manage Calendar Feeds" stuff into the Subscriptions Management wizard]</strike> -- *FIXED*
  * <strike>[http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=80 Bug #80 - Fix "Manage Subscriptions" page to support all known subscription types]</strike> -- *FIXED*
  * <strike>[http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=47 Bug #47 - Search]</strike> - *FIXED* 
  * Calendar integration:
   * <strike>[http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=65 Bug #65 - Add iCalendar feed import functionality]</strike> - *FIXED*
   * <strike>[http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=66 Bug #66 - Support calendar events in user stream]</strike> - *FIXED*
  * <strike>[http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=60 Bug #60 - Implement user defined "Stream" entities that define what appears in their feed]</strike> -- *FIXED*
  * <strike>[http://code.google.com/p/quoddy/wiki/UI Radical UI improvements]</strike> -- *FIXED*
  * <strike>[http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=62 Bug #62 - Lay groundwork for implementing subscriptions for business events / SOA integration]</strike> - *FIXED*
  * <strike>[http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=75 Bug #75 - Implement "display subscription" functionality]</strike> -- *FIXED*
  * <strike> [http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=73 Bug #73 - Port the "Scheduled Jobs" stuff from Neddick, to Quoddy]</strike> - *FIXED*
  * <strike>[http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=58 Bug #58 - Implement display of UserLists (display posts from those users)]</strike> - *FIXED*
  * <strike>[http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=63 Bug #63 - Create a Wizard for "Create New UserList"]</strike> - *FIXED*
  * <strike>[http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=54 Bug #54 - Don't display "Join This Group" link when User is already a member of the Group]</strike> - *FIXED*
  * <strike>[http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=59 Bug #59 - Fix display of UserGroups in left sidebar]</strike> - *FIXED*
  * <strike>[http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=55 Bug #55 - UserGroupController.display does not setup the collections for the left sidebar]</strike> - *FIXED*
  * <strike>[http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=64 Bug #64 - fix the "get eligible users" query for building UserLists]</strike> - *FIXED*
  * <strike>[http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=57 Bug #57 - Persist changes to members collection when saving a UserList]</strike> - *FIXED*
  * <strike>[http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=40 Bug #40 - Implement minimal profiles support]</strike> - *FIXED*
  * <strike>[http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=45 Bug #45 - Sort employment history records on Profile page]</strike> - *FIXED*
  * <strike>[http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=49 Bug #49 - Integrated Activity Stream support]</strike> - *FIXED*
  * <strike>[http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=50 Bug #50 - Support ActivityStreams syndication protocol]</strike> - *FIXED*
  * <strike>[http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=48 Bug #48 - Activity Stream support]</strike> - *FIXED*
  * <strike> Implement basic support for Business Event subscriptions from SOA via Hatteras</strike> -- *DONE*
  * <strike> Implement Activiti User Task subscriptions</strike> -- *DONE* 

TPR 1 is "code complete" and is officially released as of 8-25-2013.  See:  https://github.com/fogbeam/Quoddy/releases/tag/v0.0.0-tpr1

=== TPR2 ===

TPR 2 is the next pending release of Quoddy.  Tasks current planned for TPR2 include:

Tasks planned for TPR2:
 * Semantic tags support
 * Incorporate Semantic knowledge-base using [http://incubator.apache.org/jena/ Jena] -- PARTIALLY DONE
 * Semantic query support -- PARTIALLY DONE
 * Integration with workflow engines - surface events requiring interaction in the user's event stream and provide custom rendering of a widget that allows the user to interact with the event -- *PARTIALLY DONE*
 * [http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=77 Bug #77 - Fix search "omnibox"]
 * [http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=87 Bug #87 - #Hashtags support]
 * [http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=68 Bug #68 - add (basic) tagging support]
 * [http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=89 Bug #89 - Add ability to delete Subscriptions]
 * [http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=90 Bug #90 - Add ability to disable Subscriptions]
 * [http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=78 Bug #78 - Cleanup "advanced search" page]
 * [http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=81 Bug #81 - Fix spacing for first result on "advanced search" results page]
 * [http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=102 Bug #102 -  Add REST apis for retrieving User related information: Lists, Groups, etc.]
 * [http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=105 Bug #105 - Implement OAuth for REST API calls]
 * [http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=56 Bug #56 - Only allow post to UserGroup if user is a member of the group] 
 * [http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=67 Bug #67 - Add CalDAV support for interactive calendar events in User stream]
 * [http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=72 Bug #72 - Private messages ("share with" support?)]
 * [http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=69 Bug #69 - Implement feature to "star" or "+1" posts]
 * <strike>[http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=82 Bug #82 - Fix the "view user here" page]</strike> -- DONE
 * <strike>[http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=83 Bug #83 - Implement permalinks for stream entries]</strike> -- DONE
 * <strike>[http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=84 Bug #84 - Implement "view user profile" page]</strike> -- DONE
 * <strike>Concept mining / entity extraction support using [http://stanbol.apache.org/ Apache Stanbol]</strike> -- DONE
 * <strike>[http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=104 Bug #104 -  Add REST endpoint for retrieving user list via FOAF]</strike> -- DONE


=== TPR3  ===

Tasks planned for TPR3:
 * [http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=42 Bug #42 - Build first cut of Installer module]
 * [http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=43 Bug #43 - Build first cut of the Admin console]
 * [http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=71 Bug #71 - Add any necessary integration points for Heceta]
 * [http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=70 Bug #70 - Neddick integration]
 * SSO support
 * Add MySQL support
 * Add Firebird support
 * Add OpenIngres support
 * Add Oracle support
 * Add DB/2 support
 * [http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=91 Bug #90 - port backend to a real graph database]
 * [http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=46 Bug #46 - Add field validation for historical employment entries]
 * [http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=44 Bug #44 - Clean up handling of multiple Authentication sources]
 * More [http://code.google.com/apis/opensocial/ OpenSocial] support / [http://incubator.apache.org/rave/ Apache Rave] integration
 * Email integration
 * [http://en.wikipedia.org/wiki/XPDL XPDL support]
 * [http://www.w3.org/TR/ws-cdl-10/ WS-CDL support]
 * Discussion board / forum integration
  * [http://sioc-project.org/ SIOC integration]
 * [http://www.foaf-project.org/ FOAF integration]
 * Document Management System integration via [http://en.wikipedia.org/wiki/Content_repository_API_for_Java Java Content Repository API], [http://www.oasis-open.org/committees/tc_home.php?wg_abbrev=cmis CMIS] and/or [http://bitworking.org/projects/atom/rfc5023.html AtomPub protocol]

=== Unscheduled ===

 * [http://incubator.apache.org/wave/ Apache Wave] integration
 * [http://code.google.com/apis/documents/ Google Docs] integration
 * [http://code.google.com/apis/gdata/ GData integration]
 * integration with HRM software
 * Saved Search feature 
 * Support for whatever the [http://www.w3.org/2005/Incubator/federatedsocialweb/ Federated Social Web Working Group] rolls out
