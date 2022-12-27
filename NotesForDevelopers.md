# Gfarm - Notes for Developers

## branches to maintain

### gfarm_v2

We are currently maintaining the following 4 branches about gfarm_v2

  * trunk (for gfarm-3.0.0 release) - updates are suspended for now
  * branches/2.8 (for gfarm-2.8.0 release)
  * branches/2.7 (for gfarm-2.7.X release)
  * branches/2.6 (for gfarm-2.6.X release)

If you are fixing bugs, all of those branches (except trunk) must be fixed.  
Also, you have to create a ticket to show the change to their roadmap pages correctly:

* https://sourceforge.net/p/gfarm/tickets/milestone/gfarm-2.7.12/
* https://sourceforge.net/p/gfarm/tickets/milestone/gfarm-2.6.27/

All changes on the 2.6 branch should be be incorporated into the 2.7 branch and the 2.8 branch.
All changes on the 2.7 branch should be be incorporated into the 2.8 branch.

## things to do before commit

  * check your changes by using [wiki:checkpatch](checkpatch)
  * fix all warnings, except "warning: ignoring #pragma omp"
  * run the regression tests under the regress directory
  * if your change is a new feature, or a bug fix against already released version, please create a new ticket for the change.  
if your change is a bug fix to a new feature, and the new feature has not included in any released version yet, you don't have to create a ticket for the bug fix, because you can use an existing ticket about the new feature to record the change.  
if your change is really trivial one (e.g. fixing typo, general indentation fix), you don't have to create a new ticket, but it's recommended to record the change to an existing ticket about the changed part.  
the purpose of using ticket is the followings, and creating new ticket is necessary for the 1.
    1. to show users new features and bug fixes in the [roadmap](/apps/trac/gfarm/roadmap) page.
    2. to track changes about a specific intention for development purpose

## things to be written in your commit log

  * please write corresponding ticket number in your commit log. (e.g. "[#453]")  
because most important thing for commit logs is to record your intention. your change itself can be known by "svn diff", but your intention often cannot be. the best way to record your intention is to write ticket number, because it's possible to see multiple related commits about the intention by looking at the ticket.  
It's recommended to record ticket summary as well as ticket number in your commit log. although the summary part is somewhat redundant, this is useful for the following reasons:
    * readers of commit logs can understand your intention without looking at the ticket.
    * typo-proof. even if there is a typo in the ticket number, your intention can be understood.
    * even if we switch to another issue tracking system (we don't have such plan for now, though), and ticket numbering is changed due to the switch, we can keep track your intention after the switch.

## things to do after commit

  * please record your changeset number (e.g."[r6850]") in the comment field of the corresponding ticket.

## miscellaneous notes

  * DO NOT run autoreconf on a random OS, because some versions of libtool are buggy.  
use same version of autoconf and libtool with already committed version.  
i.e. use the following version, or just use Ubuntu 12.04 to invoke autoreconf:
    * autoconf-2.68
    * automake-1.11.3
    * libtool-2.4.2

## obsolete tickets

There are obsolete bug databases which had been used before migrating to the Trac tickets:

  * [Bugs](https://sourceforge.net/tracker/?group_id=172718&atid=862742&status=1&limit=100) (e.g. [gfarm-bug:2009543](https://sourceforge.net/tracker/?func=detail&group_id=172718&atid=862742&aid=2009543) )
  * [Feature Requests](https://sourceforge.net/tracker/?group_id=172718&atid=862745&status=1&limit=100) (e.g. [gfarm-feature-request:1687856](https://sourceforge.net/tracker/?func=detail&group_id=172718&atid=862745&aid=1687856) )
  * [Patches](https://sourceforge.net/tracker/?group_id=172718&atid=862744&status=1&limit=100) (e.g. [gfarm-patch:1234567](https://sourceforge.net/tracker/?func=detail&group_id=172718&atid=862744&aid=1234567) )
  * [Support Requests](https://sourceforge.net/tracker/?group_id=172718&atid=862743&status=1&limit=100) (e.g. [gfarm-support-request:2029906](https://sourceforge.net/tracker/?func=detail&group_id=172718&atid=862743&aid=2029906))
  * [Japanese ()](http://datafarm.apgrid.org/bugzilla-ja/buglist.cgi?&bug_status=NEW&bug_status=ASSIGNED&bug_status=REOPENED) (e.g. [gfarm-bugzilla-ja:82](http://datafarm.apgrid.org/bugzilla-ja/show_bug.cgi?id=82))

## Starting Points

  * [WikiFormatting] \-- detailed description of Wiki formatting commands
  * [TracGuide] \-- Built-in Documentation
  * [The Trac project](http://trac.edgewall.org/) \-- Trac Open Source Project
  * [Trac FAQ](http://trac.edgewall.org/wiki/TracFaq) \-- Frequently Asked Questions
  * [TracSupport] \-- Trac Support

For a complete list of local wiki pages, see [TitleIndex].
