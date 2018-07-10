---
title: Everbridge - ServiceNow Integration Admin Guide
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

With two-way integration between ServiceNow and Everbridge, you can trigger 
conditional incident creation, and automatically send notifications to the 
right IT experts, in an on-call aware fashion, through multiple 
modalities and delivery paths. Resolve incidents efficiently by launching 
collaborative war-rooms with conference-bridges and chat-channels, and escalate 
to senior management when needed. The combination of ServiceNow and Everbridge 
lets you self-manage the schedule from your smartphone. Stakeholders are kept 
informed while IT is resolving an incident. You can get a detailed report of 
the incident notifications and responses. You can also create custom workflows,
 tailored to your business process, for auto-remediation, and update of the 
 the incident in ServiceNow with resolution notes.

# Prerequisites

## Everbridge Prerequisites

* This integration requires an Everbridge product license and IT Alerting 
module license.

* Arrange for your Everbridge Engagement Manager to configure your 
Everbridge Org (tenant) to have the Everbridge - ServiceNow integration 
module deployed and licensed.

## ServiceNow Prerequisites

The following are the ServiceNow prerequisites:

* Any ServiceNow license 

* ServiceNow Fuji, Geneva, Helsinki, Istanbul, Jakarta, or Kingston version.

* A ServiceNow user that is assigned the “admin” role, or a new role that is 
customized specifically for this integration.

# Everbridge Configuration

The Everbridge - ServiceNow integration provides the ability to launch one or 
more Everbridge incidents when an alert is generated in ServiceNow. There are 
conditions on both the ServiceNow and Everbridge sides to allow fine-grained 
control over how a ServiceNow incident would launch an Everbridge incident, and 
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

2.  Choose a template that you would like to integrate with ServiceNow. This 
    template must be in the _ITA_ category and it also must be in _Live_ (not 
    _Draft_) status. For the template that you have chosen, click the 
    Pencil icon. In this example, _ServiceNow_alert_incident_template_ was 
    selected.

    ![](./assets/everbridge-incident-template.png)
    
\newpage

3.  Make note of the template variables for your template, including their 
    names and data types. In the ServiceNow configuration, we will have 
    ServiceNow incident fields that correspond to these Everbridge template 
    variables. Therefore, the names and data must match.
    
    ![](./assets/everbridge-template-variables.png)
    
    *  In our example template, there is a field, _priority, of type 
    _Single Selection_.
      
       ![](./assets/everbridge-variable-priority.png)

\newpage    
    *  That field is defined under _Incidents_ > _Priority_.
      
   ![](./assets/everbridge-variable-definition-priority.png)

## iPaaS Hook Configuration

Continuing our example, we will create a ServiceNow hook that will launch our 
incident template for all ServiceNow incidents of type 
_Report problems to ServiceNow administrators_.

1.  From the Everbridge _Settings_, click _Everbridge Open_.

    ![](./assets/everbridge-open.png)

2.  From the left-hand pane, click _iPaaS_, and then click _ServiceNow_.

    ![](./assets/everbridge-servicenow-hook.png)

\newpage 

3.  Click _New Agent_, enter _servicenow_agent_ as the name, leave the status 
    as _Enabled_, make note of the _API Key_ value for later, and click _Save_.

    ![](./assets/everbridge-new-agent.png)

4.  Find the new agent, _servicenow_agent_, from the agent list. Select the check 
    box and click the Pencil icon to _edit conditions_.

    ![](./assets/everbridge-servicenow-agent.png)

\newpage

5.  Click _New Condition_.

    ![](./assets/everbridge-new-condition.png)

6.  Set the name to _servicenow_agent_condition_, choose the incident 
    template from the _Scenario or template_ field, set the _If information has_ 
    section to _priority_ _is Not Empty_, leave the
    rest of the radio buttons as they are, and click _Save_.

    ![](./assets/everbridge-servicenow-agent-condition.png)
\newpage

## Workflow definiton (optional)

After interviewing you about your business process, the Everbridge Engagement 
Manager might produce the following example workflow. It has branching logic
so that different actions are taken if ServiceNow sends Everbridge a new 
incident or an update.

  ![](./assets/everbridge-workflow-servicenow.png)
 
Workflows are particularly powerful at sending customer information back from 
Everbridge to ServiceNow.

# Configuration of the Everbridge - ServiceNow Integration 
* Now software needs to be installed

* Arrange for your Everbridge Engagement Manager to configure your 
Everbridge Org (tenant) to have the Everbridge - ServiceNow integration 
module deployed and licensed. For that module, you will need to give the 
login credentials of your ServiceNow user.

# ServiceNow Configuration

The ServiceNow user may have assigned the “admin” role, or a new role that is 
customized specifically for this integration. The default configuration allows 
access to three default ServiceNow forms: Incidents, Change Request, and 
Problem. To access additional forms, create a role permitted to read, write, 
update, and delete as defined in the table’s Access Control.

To customize a new role:
* Create a new role named eyeShare_Integrator.

* Add the following roles to the new role:
    * itil
    * itil_admin
    * personalize
    * personalize_dictionary    

* If using Download Attachment and Upload attachment activities, create the 
following ACL Rules:
    * Read and Create operations for tables sys_attachment and 
    sys_attachment_doc
    * Create operation for table ecc_queue

* If using Import Sets, also add the following role:
    * import_transformer

In ServiceNow menu, access System Web Services tab > Properties. Select the 
following:
* Require authorization for incoming RSS requests

* Require authorization for incoming WSDL requests

That configuration will cause Everbridge to pull newly submitted records from 
ServiceNow and translate them into Everbridge incidents. Records updated or 
closed in ServiceNow can trigger update or closure of Everbridge incidents, 
and vice versa. This behavior can be customized with workflows.

\newpage 


# Try the integration

You can cause ServiceNow to trigger Everbridbge simply by creating an incident 
in ServiceNow.

![](./assets/servicenow-incident-create.png)
\newpage  
    
You will see an associated incident generated in Everbridge:

![](./assets/everbridge-servicenow-incident.png)
   
# Troubleshooting

*  If the integration is not behaving as you expect, you might first want to 
   check that Everbridge incidents are being generated for ServiceNow incidents.
   From the Everbridge _Settings_ menu, click _Everbridge Open_. 
   From the left-hand pane, click _iPaaS_ and then click _Settings_.
   In the _Activity_ table, you should see an entry, like this one, for a 
   message that was transmitted from the ServiceNow SaaS platform to the 
   Everbridge iPaaS API.
   
   ![](./assets/everbridge-ipaas-settings-activity.png)
   
   The fact that there is an entry in the _Everbridge_ID_ column indicates 
   that an incident ID was generated. Click that row in the _Activity_table, 
   and when you click _View Raw Message_, you should see JSON data, as follows, 
   which shows you the values that were passed over, from ServiceNow, in the 
   _Alert subject_??? and _Alert message_ variables.
   
   ```javascript
   {
     "header": {
       "requestId": "47d811ac-7324-4581-b701-296ecdb23f8f",
       "creationDate": "2018-05-02T17:58:23.596",
       "sourceAddress": null,
       "sourceSystemType": "ServiceNow"
     },
     "incidentDetails": {
       "sourceSystemType": "ServiceNow",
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
   _Incident Template_ and _Notification_.
   