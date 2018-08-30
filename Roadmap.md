# Quoddy Development Roadmap


## Introduction

For background on the versioning scheme and development process, see: [DevelopmentProcess](https://github.com/fogbeam/Fogcutter/wiki/Development-Process)

## Details

### TPR1

**current release** 

Tasks completed for TPR1:
  
  * <strike>[Bug #74 - Implement access control](http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=74)</strike> - *FIXED*
  * <strike>[Bug #86 - Add support for indexing and searching on comments](http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=86)</strike> -- *FIXED*
  * <strike>[Bug #93 - Exception when posting to a Group](http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=93)</strike> -- *FIXED*
  * <strike>[Bug #41 - Implement Groups support](http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=41)</strike> -- *FIXED*
  * <strike>[Bug #92 - make the Quoddy logo a clickable link everywhere](http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=92)</strike> -- *FIXED*
  * <strike>[Bug #88 - Add support for RSS Feed Subscriptions](http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=88)</strike> - *FIXED*
  * <strike>[Bug #85 - Add comments support for all stream entity types](http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=85)</strike> -- *FIXED*
  * <strike>[Bug #79 - Move the "Manage Calendar Feeds" stuff into the Subscriptions Management wizard](http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=79)</strike> -- *FIXED*
  * <strike>[Bug #80 - Fix "Manage Subscriptions" page to support all known subscription types](http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=80)</strike> -- *FIXED*
  * <strike>[Bug #47 - Search](http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=47)</strike> - *FIXED* 
  * Calendar integration:
   * <strike>[Bug #65 - Add iCalendar feed import functionality](http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=65)</strike> - *FIXED*
   * <strike>[Bug #66 - Support calendar events in user stream](http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=66)</strike> - *FIXED*
  * <strike>[Bug #60 - Implement user defined "Stream" entities that define what appears in their feed](http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=60)</strike> -- *FIXED*
  * <strike>[Radical UI improvements](http://code.google.com/p/quoddy/wiki/UI)</strike> -- *FIXED*
  * <strike>[Bug #62 - Lay groundwork for implementing subscriptions for business events / SOA integration](http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=62)</strike> - *FIXED*
  * <strike>[Bug #75 - Implement "display subscription" functionality](http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=75)</strike> -- *FIXED*
  * <strike> [Bug #73 - Port the "Scheduled Jobs" stuff from Neddick, to Quoddy](http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=73)</strike> - *FIXED*
  * <strike>[Bug #58 - Implement display of UserLists (display posts from those users)](http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=58)</strike> - *FIXED*
  * <strike>[Bug #63 - Create a Wizard for "Create New UserList"](http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=63)</strike> - *FIXED*
  * <strike>[Bug #54 - Don't display "Join This Group" link when User is already a member of the Group](http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=54)</strike> - *FIXED*
  * <strike>[Bug #59 - Fix display of UserGroups in left sidebar](http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=59)</strike> - *FIXED*
  * <strike>[Bug #55 - UserGroupController.display does not setup the collections for the left sidebar](http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=55)</strike> - *FIXED*
  * <strike>[Bug #64 - fix the "get eligible users" query for building UserLists](http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=64)</strike> - *FIXED*
  * <strike>[Bug #57 - Persist changes to members collection when saving a UserList](http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=57 )</strike> - *FIXED*
  * <strike>[Bug #40 - Implement minimal profiles support](http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=40)</strike> - *FIXED*
  * <strike>[Bug #45 - Sort employment history records on Profile page](http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=45)</strike> - *FIXED*
  * <strike>[Bug #49 - Integrated Activity Stream support](http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=49)</strike> - *FIXED*
  * <strike>[Bug #50 - Support ActivityStreams syndication protocol](http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=50)</strike> - *FIXED*
  * <strike>[Bug #48 - Activity Stream support](http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=48)</strike> - *FIXED*
  * <strike> Implement basic support for Business Event subscriptions from SOA via Hatteras</strike> -- *DONE*
  * <strike> Implement Activiti User Task subscriptions</strike> -- *DONE* 

TPR 1 is "code complete" and is officially released as of 8-25-2013.  See:  https://github.com/fogbeam/Quoddy/releases/tag/v0.0.0-tpr1

### TPR2

TPR 2 is the next pending release of Quoddy.  Tasks current planned for TPR2 include:

Tasks planned for TPR2:
 * [Bug #123 - Subscription items are showing up in the main stream, even when not explicitly added to the current Stream](http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=123)
 * [Bug #122 - Subsciptions list not being populated for the Stream management wizard](http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=122)
 * [Bug #119 - Improve UserGroup discovery](http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=119)
 * [Bug #121 - Posts to group should be identified as such, when rendered in main stream (or elsewhere)](http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=121)
 * [Bug #117 - Posts to UserGroups don't get enhanced by Stanbol](http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=117)
 * [Bug #78 - Cleanup "advanced search" page](http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=78)
 * [Bug #72 - Private messages ("share with" support?)](http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=72)
 * [Bug #81 - Fix spacing for first result on "advanced search" results page](http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=81)
 * [Bug #68 - add (basic) tagging support](http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=68 )
 * [Bug #112 - SSO support](http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=112)
 * [Bug #69 - Implement feature to "star" or "+1" posts](http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=69)
 * [Bug #111 - Apache Zeppelin integration](http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=111)
 * [Bug #102 -  Add REST apis for retrieving User related information: Lists, Groups, etc.](http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=102)
 * [Bug #106 - Semantic tags support](http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=106)
 * [Bug #110 - Apache OpenMeetings integration](http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=110) --  *PARTIALLY DONE*
 * [Bug #108 - Incorporate Semantic knowledge-base](http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=108) using [Jena](http://incubator.apache.org/jena/ ) -- PARTIALLY DONE
 * [Bug #107 - Semantic query support](http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=107) -- PARTIALLY DONE
 * [Bug #109 - Integration with workflow engines](http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=109) - surface events requiring interaction in the user's event stream and provide custom rendering of a widget that  allows the user to interact with the event -- *PARTIALLY DONE*
 * <strike>[Bug #124 - "Add to Friends" button sometimes fails to function](http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=124)</strike> -- FIXED
 * <strike>[Bug #118 - Posts to UserGroups don't render the same as the home stream view](http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=118)</strike> -- FIXED 
 * <strike>[Bug #120 -  Posts to Usergroup are not shown in active Stream, even when then UserGroup is attached to the Stream](http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=120)</strike> -- FIXED
 * <strike>[Bug #56 - Only allow post to UserGroup if user is a member of the group](http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=56)</strike> -- FIXED 
 * <strike>[Bug #116 - Post to UserGroup throws an Exception](http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=116)</strike> -- FIXED
 * <strike>[Bug #115 - User objects do not render in search results due to missing template](http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=115)</strike> -- FIXED
 * <strike>[Bug #114 - Exception when running a search against "Everything" and it matches at least one User object](http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=114)</strike> -- FIXED
 * <strike>[Bug #77 - Fix search "omnibox"](http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=77)</srike> -- DONE
 * <strike>[Bug #87 - #Hashtags support](http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=87)</strike> -- DONE (basic implementation, see bug for details)
 * <strike>[Bug #82 - Fix the "view user here" page](http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=82)</strike> -- DONE
 * <strike>[Bug #83 - Implement permalinks for stream entries](http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=83)</strike> -- DONE
 * <strike>[Bug #84 - Implement "view user profile" page](http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=84)</strike> -- DONE
 * <strike>Concept mining / entity extraction support using [Apache Stanbol](http://stanbol.apache.org/ )</strike> -- DONE
 * <strike>[Bug #104 -  Add REST endpoint for retrieving user list via FOAF](http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=104)</strike> -- DONE

TPR2 is tenatively scheduled for release in October 2015.  

### TPR3

Tasks planned for TPR3:
 * [Bug #42 - Build first cut of Installer module](http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=42)
 * [Bug #43 - Build first cut of the Admin console](http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=43)
 * [Bug #71 - Add any necessary integration points for Heceta](http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=71)
 * [Bug #70 - Neddick integration](http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=70)
 * [Bug #105 - Implement OAuth for REST API calls](http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=105)
 * [Bug #67 - Add CalDAV support for interactive calendar events in User stream](http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=67)
 * [Bug #89 - Add ability to delete Subscriptions](http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=89)
 * [Bug #90 - Add ability to disable Subscriptions](http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=90)

### TPR4

 * Add MySQL support
 * Add Firebird support
 * Add OpenIngres support
 * Add Oracle support
 * Add DB/2 support
 * Remove the hard dependency on JBoss Messaging
 * [Bug #90 - port backend to a real graph database](http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=91)
 * [Bug #46 - Add field validation for historical employment entries](http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=46)
 * [Bug #44 - Clean up handling of multiple Authentication sources](http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=44)
 * More [OpenSocial](http://code.google.com/apis/opensocial/ ) support / [Apache Rave](http://incubator.apache.org/rave/) integration
 * Email integration
 * [XPDL support](http://en.wikipedia.org/wiki/XPDL)
 * [WS-CDL support](http://www.w3.org/TR/ws-cdl-10/)
 * Discussion board / forum integration
 * [SIOC integration](http://sioc-project.org/)
 * [FOAF integration](http://www.foaf-project.org/)
 * Document Management System integration via [Java Content Repository API](http://en.wikipedia.org/wiki/Content_repository_API_for_Java), [CMIS](http://www.oasis-open.org/committees/tc_home.php?wg_abbrev=cmis) and/or [AtomPub protocol](http://bitworking.org/projects/atom/rfc5023.html)

### Unscheduled

 * [Apache Wave](http://incubator.apache.org/wave/ ) integration
 * [Google Docs](http://code.google.com/apis/documents/) integration
 * [GData integration](http://code.google.com/apis/gdata/ )
 * integration with HRM software
 * Saved Search feature 
 * Support for whatever the [Federated Social Web Working Group](http://www.w3.org/2005/Incubator/federatedsocialweb/) rolls out