Welcome to the ops wiki! We are soliciting comments and feedback on 
this pre-release draft. A summary of the current todo-list is recorded 
here:

Chapter 1
* Section 1.1: Add one or two references documenting the value
  of disaggregation, for example in spurring innovation.
  
Chapter 4
* Section 4.3/Code Repositories: Add an illustrative example or two.
  Highlight the scope of a given patch set and the corresponding
  scope of what gets triggered. Also call out what tasks happen
  “internally” to the repo  (e.g., CLA test, code review) and tasks
  what happen “externally”	(e.g., trigger Jenkins), and explain why
  tasks are not all internal in practice (although they could be).

* Section 4.3/Build-Integrate-Test:  A simple state diagram would
  be helpful.

* Section 4.3/Build-Integrate-Test:  Walk through one or two
  illustrative examples. Highlight failures, but also show the
  end result that gets published.
   
* Section 4.4: Talk about the load Fleet can put on a repo and
  how to deal with it. (Maybe as a Sidebar.)

Chapter 5
 * Section 5.1: A detailed example from Aether would be helpful in
   motivating the need for fine-grain access control, showing fields
   in a YAML file, some of which can be accessed by Principal A
   and some of which can be accessed by Principal B. Maybe this
   example works: https://gerrit.opencord.org/plugins/gitiles/aether-pod-configs/+/refs/heads/master/production/acc-gcp1/app_values/omec-control-plane.yml#20

* Section 5.2/Models & State: Say more about Migration and Versioning. Tie back to Section 4.5.

* Section 5.2/Secure Communication: Say more about secure
  communication.

* Section 5.3/QoS Profiles: Say more about Slices (Runtime Control --> Lifecycle Management)

* Section 5.4: Add a concluding section, *Revisiting GitOps*, which
  returns to the issue of control vs configuration state, using 
  specifics from the connectivity service as an example.

Chapter 6
* Section 6.1: Include example screenshots throughout.

* Section 6.1/Prometheus: Include an example Prometheus Exporter code snippet

* Section 6.1/Grafana: Include an example Prometheus Query (Panel)

* Section 6.1/Alerts: Include an example Prometheus Rule (Alert).

* Section 6.1: Explain how Grafana is linked to ElasticSearch (here or in 6.2).

Chapter 7: Eventually add a chapter on Standard Operation Procedures 

