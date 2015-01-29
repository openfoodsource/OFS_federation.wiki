# Website Design Specs
This page covers OFS website design and management.

**Table of contents**
  
* [Website purpose](#website-purpose)
* [Page naming and structuring](#page-naming-and-structuring)
 * [Proposed naming and structure](#proposed-naming-and-structure)
* [Blog Categories](#blog-categories)
 * [Proposed categories](#proposed-categories)
* [Front page purpose](#front-page-purpose)
 * [Supporting Pages](#supporting-pages)
* [People coming to/using the website](#people-coming-tousing-the-website)
* [User Groups](#user-groups)
* [Website 1.0 milestone](#website-1.0-milestone)

## Website purpose
The OFS Website provides a central access point, resource, communications and collaboration hub for OFS, Federation and related information

## Page naming and structuring
Static = page, dynamic = category
I like to name pages by actions site users might take.

### Proposed naming and structure
	Learn more
		About the Federation (orgs and people involved; history)
		About OFS Products and Services (benefits and value to local food movement)
	Get involved
		Use OFS solutions > Register / Login
			Download
		Join the Federation > users and developers
	Get Support > Register / Login
		from the Wiki
		from the Forum
	Contact us

Each page should link to other relevant pages and dynamic content via categories.  Every page ALWAYS links to any pages that nest underneath it, even if only to serve as a short description / navigation table.  Some research indicates that scrolling down is just as valuable as clicking and can make websites much more simple to navigate.  So several pages may have their own table of contents based on headings and "back to top" navigation system.

## Blog Categories
Categories for blog posts should describe who is writing and why. They are not mutually exclusive and can overlap.  For example, "Support / Announcement" or "Food Hub / Support" or "Announcement / Food Hub" or "Developer / Software" or "Developer / Services"

Consider integrating with Groups and Forums.  We'll use these to maintain a dynamic changelog for OFS versions, for example, linked from static pages such as Download and Learn About OFS

### Proposed categories
* Announcements -- official news and updates, such as version releases, official decisions, etc
* Support -- helpful information for Federation members or other OFS users
* Developer -- information from OFS software developers, such as new OFS version releases, bug fixes, changelogs, etc
* Food Hub -- information from OFS food hubs, such as tips, tricks, strategies, project writeups, etc
* Federation -- information concerning the Federation itself, written by Federation members
* Products and Services
	* Software
	* Federation services

One principle is we might want to consider to further organize this list is just settle on primary categories of mutual exclusion and nest things that aren't mutually exclusive under them.

## Front page purpose
The front page needs to quickly direct a variety of people wherever they want or need to go.  In order of importance...

1. help site visitors determine very quickly whether OFS software and Federation are relevant/useful/interesting to them
  * current and prospective OFS users
  * current and prospective food hubs
  * open source software developers who wish to contribute transparent technologies to the local food movement (anyone else?)
2. and direct them very quickly and easily to next steps they want to take
  * current OFS users:  login to download latest and access support resources; login for users of hosted services
  * prospective OFS users and food hubs:  how OFS and the Federation can benefit them; NGFN technology assessment tools; next steps (download / demo); other (technology / food hub / food cooperative) resources (hosted or linked)
  * Prospective FLOSS developers:  learn more about the OFS philosophy and guiding principles; become an OFS developer
3. show project activity.  display / link to latest activity reports (blog posts, facebook, email/forum discussions, GitHub activity, etc)

### Supporting Pages
  1. a history page w/blog link to development announcements (WP uses "categories" or "tags" for this purpose), and
  2. a page with software pictures and explanations (@guising already created that in an email).
  3. a static registration page as a gateway for downloading the latest stable version.  
  4. Placeholder page for the demo and the hosted service, with a blog link to updates on those products and services as well
  5. Placeholder page for other current/planned products and services (we can expand them out as necessary) w/links
  6. a page showing who's involved (individuals and organizations; a few sentences describing what they do/roles in organization, why they're involved, how long)
  7. how to start a food hub info/resource page (via ethan's email to jim)

# People coming to/using the website
    1. current/prospective developers
        value proposition (earn money doing something that fits their ethical/value system?)
        next steps: how to become an OFS developer; participate in development discussions via GitHub or Forums (perhaps we limit to GitHub); make announcements
    2. prospective users / federation members
        value propostion (looking for a solution to help make operating a local food hub easier, more cost-effective, user-friendly, etc? also the solution mirrors the ethics of the local food movement)
        next steps: more info on products/services (pictures / descriptions / testimonials, demo), download/register, contact us
    3. current users / prospective federation members
        value proposition (what do they gain by becoming members?)
        next steps: how to become a federation member
    5. current OFS Federation members: these people will come to the website for support, use it to refer to others (word of mouth advertising), download the latest version, read the latest news/announcements
    6. hosted service users will want a quick / easy way to login and work with their corner of shared hosted services

#User Groups
Groups will control user access and permissions as well as BuddyPress collaborative spaces (wiki/docs and forums).  Developers, Steering Committee, Assistants/Volunteers, Users will all have (often-overlapping) groups.  All support will be "Community Support" from other users or developers.  Group admins can create and destroy forums and wiki structures as they see fit.  For example, the steering committee group admin may create a forum to discuss Federation services, a collaborative doc/wiki to develop Federation service criteria.

Some standard site-wide forums should exist for user support for Federation Products and Federation Services (with specific forums under each, e.g,. for OFS, and then threads for particular issues/discussions).

Forum categories should address both "who" and "what"
	Example:  Federation Members -- discussions and decisions between user-members and developer-members about the Federation and its Products and Services
	Example:  Community Support -- for OFS users needing and giving help to others
The front page should have code of contact / forum participation information

#Website 1.0 Milestone
<https://github.com/openfoodsource/OFS_federation/milestones/OFS.org%20wp.org%20v1.0>
_each of the following should have their own issue in the milestone_
* Finalize post categories
* install Facebook / Google + integration plugins (auto-posting and widgets)
* Post Roy’s Open Food article
* install [Commons in a Box](https://commonsinabox.org) (i.e., a collaborative workspace solution)
* Determine front page layout and final site structure (page map and dynamic content, links between)
