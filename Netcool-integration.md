---
title: Everbridge - IBM Tivoli Netcool OMNIbus Integration Admin Guide
version: 1.0.0
# Dates will be automatic
#date: August 2018
#copyright-year: 2018
# Uncomment draft line if this is a draft
draft: true
---

\newpage

# History

| Version | Date    | Notes                                                    |
| ------- | ------- | -------------------------------------------------------- |
| 1.0.0   | 08/2018 | Initial release                                          |

\newpage 

# Overview

With two-way integration between Everbridge and IBM Tivoli/Omnibus Netcool (known 
as Netcool from here on), you can trigger conditional incident 
creation, and automatically send notifications to the right IT experts, in an 
on-call-schedule-aware fashion, through multiple modalities and delivery 
paths. Resolve incidents efficiently by launching collaborative war-rooms 
with conference-bridges and chat-channels, and escalate to senior management 
when needed. The combination of Netcool and Everbridge lets you self-manage 
the schedule from your smartphone. Stakeholders are kept informed while IT is 
resolving an incident. You can get a detailed report of the incident 
notifications and responses. You can also create custom workflows, tailored 
to your business process, for auto-remediation and for update of the incident 
in Netcool with resolution notes.

# Prerequisites

## Everbridge Prerequisites

* This integration requires an Everbridge product license and IT Alerting 
module license.

* Arrange for your Everbridge Engagement Manager (EEM) to
configure your Everbridge Organization (tenant) to have the 
Everbridge - Netcool integration module deployed and licensed.

## Netcool Prerequisites

The following are the Netcool prerequisites on the customer premises:

* A Netcool server, with v7.3.1 or higher of Netcool 

* A separate Windows instance on the same network as your Netcool server. This 
instance will host the Everbridge Remote Client Agent for Netcool. That agent 
facilitates bi-directional communication with your Org's Everbridge - Netcool 
integration module hosted in the Everbridge SaaS platform. The agent 
Windows instance should have the following specifications.

Item | Specifications
----- | -------------
Model | Virtual Machine 
Operating System | Windows Server 2012 R2 x64
Microsoft .NET Framework | 3.5 SP1 and 4.5.1 – (Included in the installation  package – internet connection required). NOTE: The Framework should be installed prior to the remote agent installation (install from Server Manager ==> Features ==> Web Server (IIS)).
CPU | Intel Core 4 CPU
Memory | Minimum 8 GB
Hard Drives | Minimum 10 GB storage

Send the IP address of this agent instance to your EEM for whitelisting. The 
agent is a listener that discovers and pulls Netcool records, and translates 
them into Everbridge Incidents. The remote client agent must be installed on 
a Windows instance that has access to both the Netcool server and to the 
Everbridge SaaS platform. When your EEM has arranged for the Everbridge 
Network Operations Center (NOC) to whitelist your IP address, you can test 
the communication with:

        telnet orchestration-dev.everbridge.net 5672
        telnet orchestration.everbridge.net 5672

* On the agent Windows instance, install the  FreeTDS driver. Ask your EEM to 
help you to download FreeTDS from _Everbridge Support Center_ -> _Training_ -> 
_Connectors_ -> _Netcool_

* On the agent Windows instance, install the Everbridge Remote Client Agent and 
configuration file. Your EEM can give you the configuration file and the 
download link for the agent installation binaries. Install and configure the 
integration ("remote client") middleman as follows:

The following screenshots could be confusing in that 
they show "Ayehu NG", "Ayehu", and "Ayehu NG R" brands, but those are synonymns 
for Everbridge Remote Client Agent.
\newpage

1.  Choose Custom setup:

    ![](./assets/everbridge_remote_client_agent_setup_choose_custom.png)

\newpage    
2.  Install the Comm Server component:

    ![](./assets/everbridge_remote_client_agent_setup_comm_server.png)

\newpage    
3.  Install the Netcool adapter: 

    ![](./assets/everbridge_remote_client_agent_setup_netcool.png)
    
Check if your EEM has set up the _Device_, _Comm Server_, _Integration_Module_, 
and _Queue_ on the Everbridge SaaS platform. When your EEM exports the 
_Queue configuration file_ for you, copy that file to the agent Windows 
instance at

        C:\Program Files\Ayehu\eyeShare Manager\Configuration\

Restart _"Ayehu NG Manager"_ from Windows Services control panel of the agent 
Windows instance.

# Everbridge Configuration

The Everbridge - Netcool integration provides the ability to launch one or more 
Everbridge incidents when an event is generated in Netcool. There are 
conditions on both the Netcool and Everbridge sides to allow fine-grained 
control over how a Netcool event would launch an Everbridge incident and 
over the data that is sent across to the Everbridge incident templates and 
scenarios.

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

2.  Choose a template that you would like to integrate with Netcool. This 
    template must be in the _ITA_ category and it also must be in _Live_ (not 
    _Draft_) status. For the template that you have chosen, click the 
    Pencil icon. In this example, _Netcool_event_incident_template_ was 
    selected.

    ![](./assets/everbridge-incident-template.png)
    
\newpage

3.  Make note of the template variables for your template, including their 
    names and data types. In the Netcool configuration, we will be mapping the 
    Netcool event fields to these Everbridge template variables. Therefore, the 
    names and data must match.
      
      ![](./assets/everbridge-template-variables.png)
    
    *  For example, a template could contain a field, _priority, of type 
    _Single Selection_.
      
       ![](./assets/everbridge-variable-priority.png)
       
\newpage  
    *  That field is defined under _Incidents_ > _Variables_.
      
   ![](./assets/everbridge-variable-definition-priority.png){ width=75% height=75% }

\newpage 

## iPaaS Hook Configuration

Continuing our example, we will create a Netcool hook that will launch our 
incident template for all Netcool events of type _high priority App xyz123 unresponsive_.

1.  From the Everbridge _Settings_, click _Everbridge Open_.

    ![](./assets/everbridge-open.png)

2.  From the left-hand pane, click _iPaaS_, and then click _Netcool_.

    ![](./assets/everbridge-webhooks.png)

\newpage 

3.  Click _New Agent_, enter _Netcool event agent_ as the name, leave the 
    status as _Enabled_, make note of the _API Key_ value for later, and click 
    _Save_.

    ![](./assets/everbridge-new-agent.png)

4.  Click the new agent's name, _Netcool event agent_, from the agent list.

    ![](./assets/everbridge-Netcool-agent.png)

\newpage

5.  Click _New Condition_.

    ![](./assets/everbridge-new-condition.png)

6.  Set the name to _priority_not_empty_, choose the incident 
    template from the _Scenario or template_ field, set the _If information has_ 
    section to _priority_ _is Not Empty_, leave the
    rest of the radio buttons as they are, and click _Save_.

    ![](./assets/everbridge-Netcool-agent-condition.png)
\newpage

## Workflow definiton

Depending on your business process, the EEM may help you to build a workflow 
for branching logic. The following example workflow forks to take different 
actions if Netcool sends Everbridge a new ticket versus an updated ticket.


  ![](./assets/everbridge-workflow-servicemanager.png)
 
Workflows are particularly powerful at sending custom values back from 
Everbridge to Netcool. Therefore, the EEM can work with you to design 
Everbridge incident template variables that match the values your processes 
should send.
                           

# Configuration of the Everbridge - Netcool Integration 

* No software needs to be installed

* Arrange for your EEM to configure your Everbridge Organization (tenant) to 
have the Everbridge - Netcool integration module deployed, licensed, and 
configured. For that module configuration, you will need to give your EEM the 
following:

    * IP address of your Netcool server
    * Login credentials of user for Netcool administration console on your
    Netcool server


# Netcool Configuration
These instructions assume that you have already performed the following:

1.  Install Netcool version 7.3.1 or higher

2.  Configure Netcool according to the 
[Netcool setup instructions](https://www.ibm.com/support/knowledgecenter/en/SSSHTQ_7.4.0/com.ibm.netcool_OMNIbus.doc_7.4.0/omnibus/wip/install/concept/omn_con_settingup.html)
and to [running Netcool](https://www.ibm.com/support/knowledgecenter/en/SSSHTQ_7.4.0/com.ibm.netcool_OMNIbus.doc_7.4.0/omnibus/wip/install/task/omn_con_creatingsettingupobjserv.html)

3.  Launch the Netcool administration console, and configure monitoring 
thresholds and probes on endpoints.

    ![](./assets/Netcool-administrator.png)


After configuration Everbridge will pull newly submitted records from Netcool 
and translate them into Everbridge incidents. Records updated or closed in 
Netcool can trigger update or closure of Everbridge incidents, and vice versa. 
This behavior can be customized with workflows.

\newpage 

# Try the integration

You can cause Netcool to trigger Everbridge simply by generating an event in 
Netcool. You could set up probes on endpoints to be monitored by the Netcool 
server, and then wait for a threshold to be broken. Or you can simulate an 
event by using the following Netcool command line tool as shown in the black
screen:

_nco_postmsg -user root -password "" "Identifier='Bill test example 036'" "Severity=3" "Manager='Bill'" "Summary='Test event occurred on 2018 June 20 0909'"_


![](./assets/Netcool-cmd-post-test-alert.png)
\newpage  
    
You will see an associated incident generated in Everbridge:

![](./assets/everbridge-Netcool-incident.png)
   
# Troubleshooting

*  If the integration is not behaving as you expect, you might first want to 
   check that Everbridge incidents are being generated for Netcool events. From 
   the Everbridge _Settings_ menu, click _Everbridge Open_. 
   From the left-hand pane, click _iPaaS_ and then click _Settings_.
   In the _Activity_ table you should see an entry, like this one, for a 
   message that was transmitted from Netcool to the Everbridge iPaaS API.
   
   ![](./assets/everbridge-ipaas-settings-activity.png)
   
   The fact that there is an entry in the _Everbridge_ID_ column indicates 
   that an incident ID was generated. Click that row in the _Activity_table, 
   and when you click _View Raw Message_, you should see JSON data, as follows, 
   which shows you the values that were passed over, from Netcool, in the 
   _Summary_ and _Severity_ variables.
   
   ```javascript
   {
     "header": {
       "requestId": "47d811ac-7324-4581-b701-296ecdb23f8f",
       "creationDate": "2018-05-02T17:58:23.596",
       "sourceAddress": null,
       "sourceSystemType": "IBM - Tivoli/Omnibus Netcool"
     },
     "incidentDetails": {
       "sourceSystemType": "Netcool",
       "Summary": "Problem: Processor load is too high on Server X",
       "Severity": "0""
     },
     "sourceSystemIncidentInfo": {
       "incidentMetadata": null,
       "incidentID": "Netcool-17582205",
       "incidentIdIdentifier": "Netcool-17582205"
     }
   }
   ```
   
   Now that you know that an Everbridge incident was generated, you can do 
   further troubleshooting by checking the variables and logic in your 
   Everbridge _Incident Template_ and _Notifications_.
   
