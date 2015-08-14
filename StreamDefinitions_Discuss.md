08-12-2015

Right now we have some ambiguity over how StreamDefinitions should really work and what
the implications of various permutations are.

See http://dev.fogbeam.org/bugzilla/show_bug.cgi?id=123

Looking back, I think that at one point, the idea was that the "Default" stream (which is auto-created for each user at creation time) would include "everything" or something close to "everything" by default.  And then if a user wanted a finer grained steam, they could create a new one, or edit the default.  And maybe that's still the right approach. BUT... it's tricky to do this correctly, because it's not straight-forward to include, say, posts to groups which the user was not a member of when the stream was created.  If we go down this path, we have to consider doing one of a couple of things:

* Auto add each new group membership to the "groups to include" list for that User's default StreamDefinition.
* change the query so that we simply dereference group memberships for the User so we can include posts to any group they are a member of, regardless of when they joined.  This has the disadvantage of requiring that we special-case handling the default stream, since we very explicitly would *not* want to do that for any other stream.  We *could* add a property on the StreamDefinition class, called "includeEverything" or "isDefaultStream" or something, and toggle the query based on that.  

8-13-2015

Thinking about this some more, the "Default" stream definitely should "include everything".  The idea is, the system should be maximally useful without the user needing to "do stuff", like re-configuring their stream definition(s).  The real question is just "what's the best way to implement this?"  We don't want to make too many assumptions for the default stream that interfere with the processing of the more detailed streams, but we also don't want too many special cases.


