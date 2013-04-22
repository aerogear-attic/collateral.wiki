# Versioning policy
* https://github.com/aerogear/aerogear-controller/pull/67
** action: qmx something by friday

# Release dates
* https://issues.jboss.org/browse/AEROGEAR
** waiting on jay

# Security
* Bruno should help Matthias on Unified Push spec regarding the IDM
* Review OAuth2 requirements http://lists.jboss.org/pipermail/security-dev/2013-April/001006.html
* Start a spec for cryptography usage for iOS and Android
** action: bruno setup meeting about JS security with Kris and Luke

# Controller
* Support for nested endpoints
** Support is there but bug was found (AEROGEAR-1130)

# Pipe spec feedback
* Need to add nested resources
* Perhaps we should add "cannonical" services to act as integration tests
* Timebox, due on May 3

# Scaffolding
* Security scaffolding
** Do you all agreed on my proposal ? (included abstractj's suggestion)
** OTP Scaffolding : where / when ? 
** Security scaffolding without the controller : yes / no , how ? 

# Android
* Multipart support (https://github.com/secondsun/AjugBook)
- Summers : Submit to the ML, add JIRA
* OTP (https://github.com/danielpassos/aerogear-otp-android-demo)
* Cookie Store (https://github.com/aerogear/aerogear-android/commit/c4ec15ee6579997fadc717e02927a722f22ad8ab)
** Needed for new todo auth, seems to work ok, but was a quick hack
 - summers will turn it into a PR for feedback
* Nested endpoints (testing, examples, etc) 

# Examples
* What's missing to delete todoauth instance?
** When Android cookie store is merged and pushed we can update. (AEROGEAR-1106)
* Are we going to replace *Auth-Token* by cookies? Is is still necessary?
** Bruno: file JIRA to make sure clients aren't using it (JS might be, don't remember)
** Bruno: file a JIRA to get rid of Auth-Token header on the client side
qmx: and nuke it from the face of the earth
Passos: Check todo app w/o Auth-Token

# Unified Push
* SimplePush API (client and server)
* IDM evaluation going on (See security topic)

# iOS
* nested example to go against our integration test (enhance existing TODO with support for "/project/{id}/tasks{id}/tags{id}" and go against it?) (discuss on ML)

# JavaScript
* 2.0 Roadmap/Planning this week
** Need overall roadmap <cough>qmx/jay<cough>
* Notifier/Push something to show http://wil.to/_/soon.jpg
* 1.0.1 release soon?
** Couple of bug fixes have landed / will land
* Maybe a "this [Week|Month|Day] In AeroGear blog series.
** Let people know about what is in master and on deck for the next releases etc


# Google Summer of Code
* We contacted folks that sent mail to Jay; Suggestion: Contact us via email list
* What's next ?
** Meet and greet over hangups?

# Misc
* GSoC 2013
  * Who is interested in mentoring? 
    * Kris
  * We have to reply people interested on it
  * Agenda in oksoclap until after meeting then move to wiki? Helps avoid lost content
  * Sing happy birthday to Luke? no, yes!
