title: Everbridge - Zabbix Integration Admin Guide
author: Everbridge
version: 1.0.0
date: April 2018
titlepage: true
---

\newpage

# 1. History

| Version | Date    | Notes                                                    |
| ------- | ------- | -------------------------------------------------------- |
| 1.0.0   | 04/2018 | Initial release                                          |

\newpage 

# 2. Overview

Everbridge Integration for Zabbix allows... TO BE COMPLETED WHEN I GET THE 
BLURB FROM MARKETING

# 3. Prerequisites

## 3.1. Everbridge Prerequisites

This integration requires an Everbridge product license and IT Alerting 
module license.

## 3.2. Zabbix Prerequisites

The following are the Zabbix prerequisites:

* Zabbix 3.4 or higher

* A directory for the integration to be installed on the Zabbix server

# 4. Everbridge Configuration

The Everbridge - Zabbix integration provides the ability to launch one or more 
Everbridge incidents when an alert is generated in Zabbix. There are 
conditions on both the Zabbix and Everbridge sides to allow fine-grained 
control over how a Zabbix alerts would launch an Everbridge incident and the 
data that is sent across to the Everbridge incident templates and scenarios.

\newpage

## 4.1. Incident Template Selection

In this example, we use a basic incident template with a few custom 
template variables. This assumes that you have an existing incident template 
in mind to use for this integration. If you need to create an incident 
template, refer to the Everbridge _Incident Management User Guide_ for more details.

1.  Within your organization in Everbridge, from the _Incidents_ tab, select _Templates_.

    ![](./assets/everbridge-templates.png)

2.  Choose a template that you would like to integrate with Zabbix. This 
    template must be in the _ITA_ category and it also must be in _Live_ (not 
    _Draft_) status. For the template that you have chosen, click the 
    Pencil icon. In this example, _zabbix_alert_incident_template_ was selected.

    ![](./assets/everbridge-incident-template.png)
    
\newpage

3.  Make note of the template variables for your template, including their 
    names and data types. In the Zabbix configuration, we will be mapping the 
    Zabbix alert fields to these Everbridge template variables. Therefore, the 
    names and data must match. In the example template, there are 
    _Alert message_ and _Alert subject_ fields, and they are configured to be 
    of type _Textarea_.
      
      ![](./assets/everbridge-alert-message-incident-template.png)

\newpage

## 4.2. Webhook Configuration

Continuing our example, we will create a webhook that will launch our incident 
template for all Zabbix alerts of type 
_Report problems to Zabbix administrators_.

1.  From the Everbridge _Settings_, click _Everbridge Open_.

    ![](./assets/everbridge-open.png)

2.  From the left-hand pane, click _iPaaS_, and then click _Webhook_.

    ![](./assets/everbridge-webhooks.png)

\newpage 

3.  Click _New Agent_, enter _zabbix_alert_agent_ as the name, leave the status 
    as _Enabled_, make note of the _API Key_ value for later, and click _Save_.

    ![](./assets/everbridge-new-agent.png)

4.  Click the new agent's name, _zabbix_alert_agent_, from the agent list.

    ![](./assets/everbridge-zabbix-alert-agent.png)

\newpage

5.  Click _New Condition_.

    ![](./assets/everbridge-new-condition.png)

6.  Set the name to _zabbix_alert_agent_condition_, choose the incident 
    template from the _Scenario or template_ field, set the _If information has_ 
    section to _sourceSystemType_ _==_ _ShellScriptZabbix_, leave the
    rest of the radio buttons as they are, and click _Save_.

    ![](./assets/everbridge-zabbix-alert-agent-condition.png)
\newpage

# 5. Installation and Configuration of the Everbridge - Zabbix Integration 

You will need to install this integration as the _zabbix_ user with 
sudo privileges.

These instructions assume that you have already performed the following:

1.  Install Zabbix version 3.4, or higher, according to the 
    [Zabbix documentation](https://www.zabbix.com/documentation/3.4/manual/installation "Zabbix installation instructions")

2.  Import useful Zabbix seed data such as sample items and triggers, by 
    running the database scripts, _schema.sql_, _images.sql_, and _data.sql_, 
    as described in the [Zabbix installation appendix](https://www.zabbix.com/documentation/3.4/manual/appendix/install/db_scripts) 

3.  Launch daemons, as described under the 
    ["Startup the daemons"](https://www.zabbix.com/documentation/3.4/manual/installation/install)
    heading of the Zabbix installation instructions.
    
4.  Login to the client at http:// < Zabbix server address > /zabbix

    ![](./assets/zabbix-login.png)

Install and configure the integration:

1.  After downloading _Everbridge_iPaas_Zabbix.zip_ (the integration) from the 
    Everbridge Support Center, unzip that archive to a directory on the Zabbix 
    server. On Ubuntu, use the _/usr/share/zabbix_ directory.
        
        sudo unzip Everbridge_iPaaS_Zabbix.zip - d /usr/share/zabbix/alertscripts/

2.  Use an editor, such as _emacs_ , _vim_, or _nano_ , to edit the 
    configuration file, _/usr/local/etc/zabbix_server.conf_. Your edit 
    should make a reference to the new directory, created above, by adding 
    the following line: 
      
        AlertScriptsPath=/usr/share/zabbix/alertscripts
        
3.  Use an editor to edit the authentication line in the  
    _/usr/share/zabbix/alertscripts/header.txt_ file so that you replace the 
        
        -H "Authentication: <your API Key>"

    <your API Key> with the API key you made note of at step 4.2.3 above.

4.  Change operating system properties for the integration by typing the 
    following commands at the Linux prompt.
        
        sudo chown -R zabbix /usr/share/zabbix/
        sudo chgrp -R zabbix /usr/share/zabbix/

5.  Login to the Zabbix client and click _Media Types_ from the 
    _Administration_ menu. Click the _Create Media Type_ button at the 
    top-right. Create a media type called 
    _Post to create Everbridge iPaaS incident_ by filling in fields exactly 
    as follows.
    
    ![](./assets/zabbix-media-type.png)
\newpage 
    
6.  Click _Users_ from the _Administration_ menu, and edit the _Admin_ user 
    by clicking on the _Admin_ alias:

    ![](./assets/zabbix-user-edit.png)
    
7.  Click on the _Media_ tab under _Users_ to edit the media types for that 
    user, _Admin_ . For the _Type_ field, choose 
    _Post to create Everbridge iPaaS incident_ from the selection menu. You can 
    customize the integration by clearing some of the severity check boxes, thereby
    changing the severity threshold for generating an Everbridge incident.
    
    ![](./assets/zabbix-assign-media-type-user.png)
\newpage 
    
8.  Click _Actions_ from the _Configuration_ menu, and edit an action called 
    _Report problems to Zabbix administrators_. Click  _Operations_ under 
    _Actions_. Click _New_ next to the _Operations_ label, and create a new 
    operation by filling in fields exactly as follows. It is important that the
    _Send only to_ field be set to _Post to create Everbridge incidents_
    
    ![](./assets/zabbix-action-operation.png)

That configuration will lead to the invocation of the 
Everbridge_iPaaS.sh script (the Everbridge - Zabbix integration) when a 
_Trigger_ is fired for an _Item_ on a _Host_ that is monitored by the Zabbix 
server. This process is described in the _Item_ and _Trigger_ sections of the 
[Zabbix Quickstart guide](https://www.zabbix.com/documentation/3.4/manual/quickstart/item). 
When you imported Zabbix seed data, you loaded predefined items and triggers 
that alert about problems on the host that is the Zabbix server itself. You can
see these by clicking _Hosts_ from the _Configuration_ menu, and 
selecting the _Zabbix server_ host:

![](./assets/zabbix-host-zabbix-server.png)

For example, on the _Items_ tab you can see the following item and trigger that 
could lead to the creation of an Everbridge incident.

![](./assets/zabbix-item-trigger.png)
\newpage 

# 6. Try the integration

You can produce the _Report problems to Zabbix administrators_ action by 
creating lots of processes on the host _Zabbix server_. You will see the 
effect if you click the _Latest Data_ tab under the Zabbix _Monitoring_ menu. 
Clicking the _Graph_ link next to _Processor load (1 min average per core) 
would show a chart like the following one, which indicates a threshold above 
which a _Trigger_ would fire. Shown below this chart is a trigger in 
_Problem_ status, which you can see on the _Trigger_ tab under the 
_Monitoring_ menu.

![](./assets/zabbix-graph-and-trigger.png)
\newpage  
    
Once the plotted line has stayed above that threshold for 3 minutes, you should 
see an associated incident generated in Everbridge:

![](./assets/everbridge-zabbix-alert-incident.png)
   
# 7. Troubleshooting

*  If the integration is not behaving as you expect, you might first want to 
   check that Everbridge incidents are being generated for Zabbix alerts. From 
   the Everbridge _Settings_ menu, click _Everbridge Open_. 
   From the left-hand pane, click _iPaaS_ and then click _Settings_.
   In the _Activity_ table you should see an entry, like this one, for a 
   message that was transmitted from the Everbridge_iPaaS.sh script on the 
   Zabbix server to the Everbridge iPaaS API.
   
   ![](./assets/everbridge-ipaas-settings-activity.png)
   
   The fact that there is an entry in the _Everbridge_ID_ column indicates 
   that an incident ID was generated. Click that row in the _Activity_table, 
   and when you click _View Raw Message_, you should see JSON data, as follows, 
   which shows you the values that were passed over, from Zabbix, in the 
   _Alert subject_ and _Alert message_ variables.
   
   {
     "header": {
       "requestId": "47d811ac-7324-4581-b701-296ecdb23f8f",
       "creationDate": "2018-05-02T17:58:23.596",
       "sourceAddress": null,
       "sourceSystemType": "ShellScriptZabbix"
     },
     "incidentDetails": {
       "sourceSystemType": "ShellScriptZabbix",
       "Alert subject": "Problem: Processor load is too high on Zabbix server",
       "Alert message": "Problem started at 17:58:16 on 2018.05.02. Problem name: Processor load is too high on Zabbix server. Host: Zabbix server. Severity: Warning. Original problem ID: 242. "
     },
     "sourceSystemIncidentInfo": {
       "incidentMetadata": null,
       "incidentID": "Zabbix-17582205",
       "incidentIdIdentifier": "Zabbix-17582205"
     }
   }
   
   Now that you know that an Everbridge incident was generated, you can do 
   further troubleshooting by checking the variables and logic in your 
   _Incident Template_ and _Notification_. However, if no Everbridge incident 
   was generated, a likely cause is that the API key was not copied into the
   _header.txt_ file.
   
