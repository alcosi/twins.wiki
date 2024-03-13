# Alcosi Twins - Virtual twins

## Twins
Cloud-based virtual twin management platform with the possibility of deep adaptation to the subject scope
* projects
* resources
* tasks
* documents
* construction tools
* construction work
* etc. 
with the possibility of deep adaptation to the subject scope 


## What is virtual twins?

In fact, this is a card with a description of any object or action from the real world. 
Which has some kind of life cycle and links with other cards

## Bigger than JIRA
JIRA Issue — only for IT  
vTwin — for all scopes

## JIRA world

Issue types:
* bug
* task
* new feature
* improvement

## Twins world
### IT Scope

QA

* test case
* test plan
* test run

Sys admin
* server
* router
* vm
* modem

PM
* project
* sprint
* document
* component

## Twin world

Office manager scope

* notebook
* mobile phone
* coffee machine
* boiler

## Twin world

Elpmee scope

* employees
* projects
* task
* tools
* supply

## TwinFlow 
Life flow for Twin  
== JIRA workflow  
== State Machine  
Status —-------- Transition —---------> Status —-------- Transition —---------> Status

## Examples
IT scope
* bug: in backlog —- start working —-> in process
* sprint: in process —- release —-> released (нет в JIRA)
* document: actual —- invalidate —-> out of date
* server: turned on —- send to repair —-> in repairing
* virtual container: free —- use —-> used
* requirement: draft —- send to approve —-> need approvement

## Examples
Elpmee Scope
* project: under approve —- start work —-> in work
* employee: active —- send on vacation —-> on vacation
* tool: free—- hand over —-> under repair
* work: backlog —- start work —-> in progress

## TwinLink
Logical links between twins

### JIRA: 
* task TS-45 ***duplicate by*** task TS-12
### Twins:
* task TS-12 ***released in*** version VN-23
* tool TL-90 (perforator) ***in use*** by employee UR-456 (Alex)
* employee UR-456 (Alex) ***responsible for*** work WK-14 (dismantling)
* server SV-31 (31.130.301.2) ***used for*** project PRJ-12 (Hutkigrosh)

## TwinLink
Any link is bidirectional
Elpmee scope
* tool TOOL-67 (chainsaw) ***transferred to*** employee UR-458 (Alex)
* employee UR-458 (Alex) ***use the*** tool TOL-67 (chainsaw)  

* supply ML-32 (cable) ***aims to*** work WK-33 (electric work)
* work WK-33 (electric work) ***needs to*** material ML-32 (cable)

## Twiget 
UI element for displaying data about a twin

* richtext field
* description list
* some list
* table

## Twiget: description list
JIRA task details field  
  
![image](https://github.com/alcosi/twins/assets/161473225/e6524b17-431d-400e-9e74-cf3813a37db0)

## Twiget: rich text panel

JIRA task description  
  
![image](https://github.com/alcosi/twins/assets/161473225/30f254c8-2ca7-4969-8388-28905c976793)  

## Twiget: history
JIRA task history  
  
![image](https://github.com/alcosi/twins/assets/161473225/b887cb3f-d922-47a0-8e5b-af4b8b2f997f)  

## Twiget: links table 
Tasks included in sprint  
Not available in JIRA, because Sprint in JIRA is not an issue type  
  
![image](https://github.com/alcosi/twins/assets/161473225/a2a04709-e866-4055-97fa-fffc328124f1)  

## Twiget Library

* For mobile apps - simple and compact
* For web - complex and configurable
* Lots of universal
* Some of them only for specific scopes

## Twiget Library

There should be UI examples for Elpmee here. Tools list page.  

Mobile  
Simple page with upper tabs, for each status (in work, under repair, free). Each tab will display list of tools.  
  
Web  
Complex table
* on rows: tools
* on columns: 
  - projects
  - employees
  - statuses

## MVP
* Correct database architecture
* API for base entities
* Common twigets, without customization. Hardcode possible

## MVP: database
### twin
* id
* twin_type_id
* name
### twin_type
* id
* name
### twin_link
* id
* forword_name
* backword_name
### twin_link_map
* id
* src_twin_id
* dst_twin_id
* twin_link_id
### twiget
* id
* machine_name
### twin_twiget_map
* id
* twin_type_id
* position
* twiget_id
* twiget_config
### twin_status
* id
* name
* twin_type
### twin_transition
* id
* src_status_id
* dst_status_id
* validator
* post_function 

## Twin: api
* getTwinsByType
* getTransitionsByTwin