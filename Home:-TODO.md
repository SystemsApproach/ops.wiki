Welcome to the ops wiki! We are soliciting comments and feedback on 
this pre-release draft. A summary of the current todo-list is recorded 
here:

Chapter 2
* Section 2.2: Discussion of stakeholders needs to say something about
  service providers (perhaps in a sidebar), which has implications how
  enterprises specify what edge apps to run. (Related to edge app bullet
  in Chapter 5.)

Chapter 4
* Section 4.3.1: Add an illustrative example or two. 
  Highlight the scope of a given patch set and the corresponding
  scope of what gets triggered. Also call out what tasks happen
  “internally” to the repo  (e.g., CLA test, code review) and tasks
  what happen “externally” (e.g., trigger Jenkins), and explain why
  tasks are not all internal in practice (although they could be).

* Section 4.3.2: Report how many Jenkins jobs there are for Aether 
  and give an illustrative example or two. (Categorize, if possible.)
   
* Section 4.4: Talk about the load Fleet can put on a repo and
  how to deal with it. (Maybe as a Sidebar.)

Chapter 5
* Section 5.2.6: Explain how secrets are managed.

* Section 5.3: Need to talk about how edge apps are modeled
  (perhaps in its own subsection), and lifecycle managed.
  (Related to stakeholder bullet in Chapter 2.)
  

Chapter 6
* Include example screenshots throughout.

* Section 6.1.1: Include an example Prometheus Exporter cod snippet

* Section 6.1.2: Include an example Prometheus Query used in a Panel

* Section 6.1.3: Include an example Prometheus Rule used in an Alert

* Section 6.2: Explain how ElasticSearch integrates into Grafana

Chapter 7: Eventually add a chapter on Standard Operation Procedures 

