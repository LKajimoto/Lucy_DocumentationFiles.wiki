---
title: Everbridge - Micro Focus (HPE or HP) Service Manager Integration Admin Guide
version: 1.0.0
# Dates will be automatic
#date: July 2018
#copyright-year: 2018
# Uncomment draft line if this is a draft
draft: true
---

\newpage

# History

| Version | Date    | Notes                                                    |
| ------- | ------- | -------------------------------------------------------- |
| 1.0.0   | 07/2018 | Initial release                                          |

\newpage 

# Overview

With two-way integration between Everbridge and Service Manager from Micro 
Focus (previously known as Hewlett Packard Enterprise and as Hewlett 
Packard), you can trigger conditional incident creation, and automatically send 
notifications to the right IT experts, in an on-call-schedule-aware fashion, 
through multiple modalities and delivery paths. Resolve incidents efficiently 
by launching collaborative war-rooms with conference-bridges and chat-channels, 
and escalate to senior management when needed. The combination of Service 
Manager and Everbridge lets you self-manage the schedule from your smartphone. 
Stakeholders are kept informed while IT is resolving an incident. You can get 
a detailed report of the incident notifications and responses. You can also 
create custom workflows, tailored to your business process, for 
auto-remediation and for update of the incident in Service Manager with 
resolution notes. 

# Prerequisites

## Everbridge Prerequisites

* This integration requires an Everbridge product license and IT Alerting 
module license.

* Arrange for your Everbridge Engagement Manager (EEM) to
configure your Everbridge Organization (tenant) to have the Everbridge - Service Manager 
integration module deployed and licensed.

## Service Manager Prerequisites

The following are the Service Manager prerequisites on the customer premises:

* A Service Manager server, with v9.3 or higher of Service Manager. 

* A Service Manager user that is assigned the “System Administration” role.

* A separate Windows instance on the same network as your Service Manager 
server. This instance will host the Everbridge Remote Client Agent for Service 
Manager. That agent facilitates bi-directional communication with your Organization's 
Everbridge - Service Manager integration module hosted in the Everbridge SaaS 
platform. The agent Windows instance should have the following specifications.

\newpage
Item | Specifications
----- | -------------
Model | Virtual Machine 
Operating System | Windows Server 2012 R2 x64
Microsoft .NET Framework | 3.5 SP1 and 4.5.1 – (Included in the installation  package – internet connection required). **NOTE:** The Framework should be installed prior to the remote agent installation (install from Server Manager ==> Features ==> Web Server (IIS)).
CPU | Intel Core 4 CPU
Memory | Minimum 8 GB
Hard Drives | Minimum 10 GB storage

Send the IP address of this agent instance to your EEM for whitelisting. The 
agent is a listener that discovers and pulls Service Manager records, and 
translates them into Everbridge Incidents. The remote client agent must be 
installed on a Windows instance that has access to both the Service Manager 
server and to the Everbridge SaaS platform. When your EEM has arranged for the 
Everbridge Network Operations Center (NOC) to whitelist your IP address, you 
can test the communication with:

        telnet orchestration-dev.everbridge.net 5672
        telnet orchestration.everbridge.net 5672

* On the agent Windows instance, install the Everbridge Remote Client Agent and 
configuration file. Your EEM can give you the configuration file and the 
download link for the agent installation binaries. Install and configure the 
integration ("remote client") middleman as follows:

    The following screenshots could be confusing in that 
    they show "Ayehu NG", "Ayehu", and "Ayehu NG R" brands, but those are 
    synonymns for Everbridge Remote Client Agent.

\newpage
1.  Choose Custom setup:

    ![](./assets/everbridge_remote_client_agent_setup_choose_custom.png)

\newpage    
2.  Install the Comm Server component:

    ![](./assets/everbridge_remote_client_agent_setup_comm_server.png)

\newpage    
3.  Install the Service Manager adapter: 

    ![](./assets/everbridge_remote_client_agent_setup_servicemanager.png)
    
Check if your EEM has set up the _Device_, _Comm Server_, _Integration_Module_, 
and _Queue_ on the Everbridge SaaS platform. When your EEM exports the 
_Queue configuration file_ for you, copy that file to: 

        C:\Program Files\Ayehu\eyeShare Manager\Configuration\

on the agent Windows instance. Restart _"Ayehu NG Manager"_ from 
Windows Services control panel of the agent Windows instance.


# Everbridge Configuration

The Everbridge - Service Manager integration provides the ability to launch one 
or more Everbridge incidents when a Service Manager form object is created 
(Incident, Change, Problem, and so forth). There are conditions on both the Service 
Manager and Everbridge sides to allow fine-grained control over how a Service 
Manager ticket would launch an Everbridge incident, and over the data that is 
sent across to the Everbridge incident templates and scenarios.

\newpage

## Incident Template Selection

In this example, we use a basic incident template with a few custom 
template variables. This assumes that you have an existing incident template 
in mind to use for this integration. If you need to create an incident 
template, refer to the Everbridge _Incident Management User Guide_ for more 
details.

1.  Within your organization in Everbridge, from the _Incidents_ tab, select 
_Templates_.

    ![](./assets/everbridge-templates.png)

2.  Choose a template that you would like to integrate with Service Manager. 
    This template must be in the _ITA_ category and it also must be in _Live_ 
    (not _Draft_) status. For the template that you have chosen, click the 
    Pencil icon. In this example, _Service Manager_alert_incident_template_ was 
    selected.

    ![](./assets/everbridge-incident-template.png)
    
\newpage

3.  Make note of the template variables for your template, including their 
    names and data types. In the Service Manager configuration, we will have 
    Service Manager incident fields that correspond to these Everbridge 
    template variables. Therefore, the names and data must match.
    
    ![](./assets/everbridge-template-variables.png)
    
    *  For example, a template could contain a field, _priority, of type 
    _Single Selection_.
      
       ![](./assets/everbridge-variable-priority.png)

\newpage    
    *  That field is defined under _Incidents_ > _Variables_.
      
   ![](./assets/everbridge-variable-definition-priority.png){ width=75% height=75% }

\newpage 
## iPaaS Hook Configuration

Continuing our example, we will create a Service Manager hook that will launch 
our incident template for all Service Manager incidents of type 
_high priority App xyz123 unresponsive_.

1.  From the Everbridge _Settings_, click _Everbridge Open_.

    ![](./assets/everbridge-open.png)

2.  From the left-hand pane, click _iPaaS_, and then click _HPSM_ or 
_Micro Focus Service Manager_.

    ![](./assets/everbridge-servicemanager-hook.png)

\newpage 

3.  Click _New Agent_, enter _Service Manager_agent_ as the name, leave the 
    status as _Enabled_, make note of the _API Key_ value for later, and click 
    _Save_.

    ![](./assets/everbridge-new-agent.png)

4.  Find the new agent, _Service Manager_agent_, from the agent list. Select 
    the check box and click the Pencil icon, to _edit conditions_.

    ![](./assets/everbridge-servicemanager-agent.png)

\newpage

5.  Click _New Condition_.

    ![](./assets/everbridge-new-condition.png)

6.  Set the name to _priority_not_empty_, choose the incident 
    template from the _Scenario or template_ field, set the _If information has_ 
    section to _priority_ _is Not Empty_, leave the
    rest of the radio buttons as they are, and click _Save_.

    ![](./assets/everbridge-servicemanager-agent-condition.png)
\newpage

## Workflow definiton

Depending on your business process, the EEM may help you to build a workflow 
for branching logic. The following example workflow forks to take different 
actions if Service Manager sends Everbridge a new ticket versus an updated ticket.


  ![](./assets/everbridge-workflow-servicemanager.png)
 
Workflows are particularly powerful at sending custom values back from 
Everbridge to Service Manager. Therefore, the EEM can work with you to design 
Everbridge incident template variables that match the values your processes 
should send.
                           

# Configuration of the Everbridge - Service Manager Integration 
* No software needs to be installed

* Arrange for your EEM to configure your Everbridge Organization (tenant) to have the 
Everbridge - Service Manager integration module deployed and licensed. For that 
module, you will need to give the login credentials of your Service Manager 
user to the EEM.

# Service Manager Configuration

To allow Everbridge to communicate with the Service Manager server, add 
External Access service to the Service Manager configuration, as follows:
* In the Service Manager client go to _Tailoring_ > _Web Services_ > 
_WSDL Configuration_.

* In the Service Name field, enter “ExternalAccess” and click _Search_.

* Verify that the “Object Name” field is set with “ExternalAccess”.

* Click Add.

    ![](./assets/servicemanager-wsdl-configuration-external-access.png)

The Service Manager module does not discover fields of which the names contain 
spaces and special characters. Only alphabetical characters and numbers are 
allowed and, therefore, the captions of such fields must be edited. To edit your 
captions:
* In the Service Manager client go to _Tailoring_ > _Web Services_ > 
_WSDL Configuration_.

* In the Service Name field, enter the form name and click Search.

* Go to the Fields tab and edit the caption.


After configuration Everbridge will pull newly submitted records from 
Service Manager and translate them into Everbridge incidents. Records updated 
or closed in Service Manager can trigger update or closure of Everbridge 
incidents, and vice versa. This behavior can be customized with workflows.

\newpage 


# Try the integration

You can cause Service Manager to trigger Everbridge simply by creating an 
incident in Service Manager.

![](./assets/servicemanager-incident-create.png)
\newpage  
    
You will see an associated incident generated in Everbridge:

![](./assets/everbridge-servicemanager-incident.png)
   
# Troubleshooting

*  If the integration is not behaving as you expect, you might first want to 
   check that Everbridge incidents are being generated for Service Manager 
   incidents. From the Everbridge _Settings_ menu, click _Everbridge Open_. 
   From the left-hand pane, click _iPaaS_ and then click _Settings_.
   In the _Activity_ table, you should see an entry, like this one, for a 
   message that was transmitted from the Service Manager SaaS platform to the 
   Everbridge iPaaS API.
   
   ![](./assets/everbridge-ipaas-settings-activity.png)
   
   The fact that there is an entry in the _Everbridge_ID_ column indicates 
   that an incident ID was generated. Click that row in the _Activity_table, 
   and when you click _View Raw Message_, you should see JSON data, as follows, 
   which shows you the values that were passed over, from Service Manager, in 
   the _priority_ and _short description_ variables.
   
   ```javascript
   {
     "header": {
       "requestId": "47d811ac-7324-4581-b701-296ecdb23f8f",
       "creationDate": "2018-05-02T17:58:23.596",
       "sourceAddress": null,
       "sourceSystemType": "Service Manager"
     },
     "incidentDetails": {
       "sourceSystemType": "Service Manager",
       "priority": "2- High",
       "short description": "App xyz123 unresponsive"
     },
     "sourceSystemIncidentInfo": {
       "incidentIdIdentifier”: “INC00001234”
     }
   }
   ```
   
   Now that you know that an Everbridge incident was generated, you can do 
   further troubleshooting by checking the variables and logic in your 
   Everbridge _Incident Template_ and _Notification_.
   
