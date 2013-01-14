## M8
January, 30th
CR1->M8
then creating new CR1
# Pagination
1) Solidify design in a specific doc.
2) Each team define its work required as specific jira's and estimate
http://aerogear.org/docs/specs/
3) Define the actual client interface contract through this the REST aPI document.
4. Clients impl to that, and controller impl to that.
Concerns:
<kris will write here about bourbon>
- PagingProvider?
 - Can't design for single server impl
 - Need to find examples of different service providers to show differences / test against
 -- Reddit, Twitter
 Summers:
 - To plug paging into Pipe
 -- Need way to configure sending
 --- /foo/bar/$page
 --- /foo/bar?page=$n
 --- curl -d {page=$n} /foo/bar
 --- curl -H{AG-PAGE=$n} /foo/bar
 -- Need way to configure parsing
 -- Need way to configure next() prev?
 -- Should it be easier to extend RestPipe vs plug into Pipe?
 
 Matthias:
 API "requirements"??
 - next
 - first
 - per page
 - etc 
The details/impl should be in the impl (e.g. TwitterPagingImpl etc)
- CDI interceptors for paging on JAX-RS?
 
Deadline: Late 16th, early 17th
 
## JIRA
- Why are there still unassigned issues
## aerogear-security
- No huge changes, only updates on picketlink IDM
## aerogear-controller
- paging (server API)
- We should spend some time testing it
- Hold and save it to CR2? https://github.com/aerogear/aerogear-controller/pull/39
- SwitchYard/Camel Integration - https://gist.github.com/4152998
## Paging Client API
- PageContext? PagedList?
- must be flexible (Kris)
## AeroGear iOS
- ready for CR1, **BUT!!!** the paging is completely missing
- Xcode project templates -> 1.0.0
- CoreData support: move to 2.0.0
  * some issues with the underlying AFIncrementalStore
## AeroGear JS
- almost ready for CR1, a few JIRAs left
- Custom download builder is hot! lholmquist++
  * OpenShift issue?
## AeroGear Android
 - Update(remove) Year in licenses [qmx?]
 - Create util classes
 - Add documentation
 - Almost ready for M8 (if I guessed right on paging)
 - PageContext mostly done (needs testing)
 - Add Paging to TODO
