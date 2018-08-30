---
title: Everbridge - IBM QRadar Integration Admin Guide
version: 1.0.0
# Dates will be automatic
#date: August 2018
#copyright-year: 2018
# Comment draft line once this is no longer a draft
draft: true
---

\newpage

# History

| Version | Date    | Notes                                                    |
| ------- | ------- | -------------------------------------------------------- |
| 1.0.0   | 08/2018 | Initial release                                          |

\newpage 

# Overview

The integrated IBM QRadar-Everbridge solution allows you to automatically
identify the right IT personnel when they are absolutely required and engage
with them in a matter of minutes. IT service disruptions and outages can harm
business operations, disrupt your IT teams, impact your customers and ultimately
your company’s bottom line. These disruptions are usually due to cyber attacks,
data breaches, DDOS attacks, critical application outages, ERP failure, EMR
outages, natural disasters, network and infrastructure failures, or human errors.
When they occur, IT organizations need to respond immediately to resolve
incidents quickly and minimize their impact on the business.

Everbridge Integration for IBM QRadar helps organizations to automate
communications, collaboration, and orchestration tasks and processes to resolve
IT issues faster. The solution provides IT workforce on-call schedule
management, multi-modal targeted notifications, automated escalation, 1-click
smart conferencing, 1-click ChatOps channel, automated remediation workflow
execution, to help to engage the right staff and resolve the offenses generated
in IBM QRadar faster. With Everbridge, turn your IBM QRadar instance into an
incident management and response automation system for consistent, predictable,
and shorter incident resolution times.

# Prerequisites

## Everbridge Prerequisites

This integration requires an Everbridge product license and IT Alerting module
license.

## IBM QRadar Prerequisites

The following are the IBM QRadar prerequisites:

*  IBM QRadar SIEM version 2.7.8 or higher

\newpage

# Everbridge Configuration

The Everbridge IBM QRadar integration provides the ability to automatically or 
manually launch an Everbridge incident when an offense is generated in IBM 
QRadar and add a link in the IBM QRadar offense's note to the Everbridge 
delivery details page. There are conditions on both the IBM QRadar and 
Everbridge sides to allow finer-grained control over the types of IBM QRadar
offenses that will launch Everbridge incidents and the variables that are 
sent to the Everbridge incident templates and scenarios.

## Incident Template

In this example, we use a basic incident template with a few custom template
variables. This assumes that you have an existing incident template in mind to
use for this integration. If you need to create an incident template, refer to
the Everbridge _Incident Management User Guide_ for more details.

1.  Within your organization in Everbridge, select _Templates_ from the
    _Incidents_ tab

    ![](./assets/everbridge-templates.png)

\newpage

2.  Choose (or create) a template that you want to integrate with IBM QRadar. 
    This template must be in the _ITA_ category and it also must be in _Live_
    (not _Draft_) status. If you are using an existing  template, click the 
    Pencil icon. In our example, _QRadar_ was selected.

    ![](./assets/everbridge-incident-template.png)

\newpage

3.  Make note of the template variables for your new or existing template, 
    including their names and data types. In the IBM QRadar configuration, you 
    will map the IBM QRadar offense fields to these Everbridge template
    variables, so the names and data must match.

    ![](./assets/everbridge-template-variables.png)

    *  For example, in the example template there is a _Severity_ single select
       field with values of _Low_, _Medium_, and _High_:
      
      ![](./assets/everbridge-severity.png)
      
\newpage

## Webhook Configuration

Continuing our example, we will create a webhook that will launch our incident
template for all IBM QRadar offenses with a non-empty name. Note that you can
use multiple conditions in order to meet the needs of your business processes;
some common conditions are to only launch incidents for a specific
offense type and/or to restrict Everbridge incidents to a set of 
severities/priorities. You can also create separate conditions to launch
different incident templates or scenarios for different kinds of offense data. 

1.  From the _Settings_ tab, click _Everbridge Open_.

    ![](./assets/everbridge-open.png)

\newpage

2.  From the left-hand navigation pane, click _iPaaS_ and then click _Webhook_.

    ![](./assets/everbridge-webhooks.png)

\newpage

3.  Click _New Agent_, type **QRadar** as the name, leave the status as
    _Enabled_, make note of the _API Key_ value for later, and click _Save_.

    ![](./assets/everbridge-new-agent.png)
    
\newpage

4.  Click the new agent name, _QRadar_, from the agent list.

    ![](./assets/everbridge-qradar-agent.png)

5.  Click _New Condition_.

    ![](./assets/everbridge-new-condition.png)
\newpage

6.  Set the name to _QRadar offense_, choose the incident template from
    the _Scenario or template_ field, set the _If information has_ section to
    _Name_ : _Is Not Empty_, leave the rest of the radio
    buttons as they are, and click _Save_.
    
    Note, in this case, we are going to add filtering on the IBM QRadar side, so
    we have set up a permissive condition on the Everbridge webhook side (most,
    if not all, offenses will have a non-empty name). If need be, you can filter 
    offenses on both the Everbridge and IBM QRadar sides if your use case 
    requires it. 

    ![](./assets/everbridge-qradar-condition.png)

\newpage

# QRadar Configuration

## Installation

### Downloading the App from the IBM X-Force App Exchange

1.  To find the integration, visit the
    [IBM X-Force App Exchange](https://exchange.xforce.ibmcloud.com/hub).
    
    ![](./assets/ibm-xforce-app-exchange.png)
    
\newpage    
    
2.  Filter by the _QRadar_ brand and search for _Everbridge_ to find the 
    integration (or click
    [this link](https://exchange.xforce.ibmcloud.com/hub/QRadar?q=Everbridge)).
    
    ![](./assets/ibm-xforce-app-exchange-search.png)
    
3.  Click _Everbridge Integration for QRadar_ and click the _Download_ 
    button to download the integration distribution archive. You can also 
    download this documentation from that page.

### Installing the Downloaded App

Now that you have downloaded the app archive, here is how you install it:

1.  Make sure that you are still logged in as an administrator.

\newpage

2.  Click the _Admin_ Tab.

    ![](./assets/qradar-admin.png)

\newpage

3.  In the _System Configuration_ section, click the _Extension Management_ 
    icon.
    
    ![](./assets/qradar-extensions-management.png)
    
\newpage    
    
4.  Click the _Add_ button.

    ![](./assets/qradar-add-new-extension.png)
    
\newpage    
    
5.  Click _Browse_ to choose the archive that you previously downloaded.

    ![](./assets/qradar-add-new-extension-everbridge-zip.png)
    
\newpage    
    
6.  Check _Install immediately_ and click _Add_.

    ![](./assets/qradar-add-new-extension-everbridge.png)
    
\newpage    
    
7.  Once QRadar has validated the install, click the _Install_ button.

    ![](./assets/qradar-add-new-extension-everbridge-success.png)

\newpage
    
8.  After the extension has been successfully installed, click _OK_ to close
    the installation window. You can then close the _Extensions Management_
    window.

    ![](./assets/qradar-extensions-management-everbridge.png)

## Configuring the QRadar Authorized Service Authentication Token

This integration needs to connect to QRadar to load offense data and add 
offense notes. In order to be able to use the QRadar API, you need to use an
authorized service and its associated token.

### Creating a New QRadar Authorized Service

1.  Make sure that you are still logged in as an administrator.

\newpage

2.  Click the _Admin_ Tab.

    ![](./assets/qradar-admin.png)
    
\newpage    
    
3.  Click _Authorized Services_ in the _User Management_ section.

    ![](./assets/qradar-authorized-services.png)

\newpage

4.  Click _Add Authorized Service_.

    ![](./assets/qradar-add-authorized-service.png)

\newpage

5.  Enter a descriptive name for this service. You can optionally add an expiry
    date or choose _No Expiry_.
    
    ![](./assets/qradar-add-authorized-service-everbridge.png)

\newpage

6.  Click _Create Service_.

    ![](./assets/qradar-created-authorized-service.png)

\newpage
    
7.  Click the newly created row and copy the _Selected Token_ value. You will 
    need this value for the [Authorized Service Token](#authorized-service-token)
    in the _QRadar Connection Configuration_ section of the integration's
    configuration.

    ![](./assets/qradar-everbridge-token.png)

\newpage
    
8.  Close the _Authorized Services_ pop-up and click _Deploy Changes_ at the top
    to ensure that the new authorized service is available for use.

    ![](./assets/qradar-admin-undeployed-changes.png)

For more details, see the
[QRadar authorized service documentation](https://www.ibm.com/support/knowledgecenter/SS42VS_7.2.8/com.ibm.qradar.doc/c_qradar_adm_man_auth_service.html).

## Configuring the Everbridge QRadar Integration

Once you have installed the Everbridge QRadar Integration app, it needs to be 
configured before it can be used to launch incidents in the Everbridge platform.

1.  Make sure that you are still logged in as an administrator.

\newpage

2.  Click the _Admin_ Tab.

    ![](./assets/qradar-admin.png)

\newpage

3.  Scroll to the _Plug-ins_ section.
    
    ![](./assets/qradar-admin-plugins.png)

\newpage
    
4.  Click the _Everbridge QRadar Integration_ icon.

    ![](./assets/qradar-everbridge-configuration.png)

\newpage

5.  The majority of fields in the configuration's form have information icons
    with pop-up help text. You can mouse-over any of these to see the help text.
    
    The next subsections will cover the more notable fields in this form.
    
    Once you have completed the configuration, click _Save_ to save the current
    configuration values.
    
    If there are any errors with the values that you have entered, the 
    configuration changes will not be saved. Error messages will be shown at
    the top of the form and the relevant fields will be highlighted:
    
    ![](./assets/qradar-everbridge-configuration-error.png)
    
### Everbridge Connection Configuration

#### Base URL

\mbox{}

This field defaults to `https://ipaas-ingestion.everbridge.net` and should only
be changed in testing or development environments. For production integrations,
it should be left empty or set to `https://ipaas-ingestion.everbridge.net` in
order to use the default.

#### API Key

\mbox{}

This required field is the _API Key_ configured in the 
[Webhook Configuration](#webhook-configuration) section.

### QRadar Connection Configuration

#### Authorized Service Token

\mbox{}

This required field is the token configured in
[Configuring the QRadar Authorized Service Authentication Token](#configuring-the-qradar-authorized-service-authentication-token).

Refer to the
[QRadar authorized service documentation](https://www.ibm.com/support/knowledgecenter/SS42VS_7.2.8/com.ibm.qradar.doc/c_qradar_adm_man_auth_service.html)
for more details.

### Incident Creation

#### Automatically create incidents?

\mbox{}

Check this box if you would like to automatically create incidents. If you do
check this box, you should consider setting the _Incident creation filter_ and
_Polling Interval (Seconds)_ fields as well.

#### Incident creation filter

\mbox{}

New QRadar offenses matching this filter will be sent to the Everbridge platform
as new incidents. This integration will keep track of the latest offense ID that
was sent in order to prevent duplicate incidents.

See the
[QRadar filter syntax documentation](https://www.ibm.com/support/knowledgecenter/SS42VS_7.2.8/com.ibm.qradar.doc/c_rest_api_filtering.html) 
for more details.

Note that if _Automatically create incidents?_ is not selected, this field is 
disabled.

**Examples**

*  Open offenses with a severity of 5 or higher:

       status = 'OPEN' and severity >= 5

*  Unassigned offenses with a magnitude greater than 2 OR 4 or more source IP 
   addresses

       assigned_to is null and (magnitude > 2 or source_count >= 4)

#### Polling Interval (Seconds)

\mbox{}

This controls how frequently in seconds to check QRadar for new offenses. If 
unspecified, it defaults to 30 seconds.

Note that if _Automatically create incidents?_ is not selected, this field is
disabled.

#### Delivery Details Note Prefix

\mbox{}

Successful incident creation (both automatic and manual) will add a URL to the 
Everbridge delivery details page in a note on the offense. The value specified
here will be the text prefix or label that begins the note and precedes the URL.
If unspecified, it defaults to `Everbridge Delivery Details:`.

### Incident Mapping

Incident mappings provide a way to map or transform QRadar offense data to 
Everbridge incident variables.

![](./assets/qradar-everbridge-configuration-incident-mapping.png)

\newpage

You can add a new mapping by clicking _New Mapping_ near the bottom of the form:

![](./assets/new-mapping.png){border=0}

To remove a mapping, click the Trash Bin at the end of that mapping's row:

![](./assets/trash-can.png){border=0}

To save your changes, click the _Save_ button:

![](./assets/save-button.png){border=0}

And lastly, to discard any unsaved changes, click the _Reset_ button:

![](./assets/reset-button.png){border=0}

You should have a mapping for each of the incident variables in your incident
template or scenario.

#### Everbridge Incident Variable

\mbox{}

The values in the _Everbridge Incident Variable_ column (aside from the
_External Incident ID_) should match the exact incident variable names, 
including their case, that you used in the
[Incident Template](#incident-template) section.

#### QRadar Value

\mbox{}

The values in the _QRadar Value_ column represent the value that will be used
for the corresponding _Everbridge Incident Variable_, which is generally a
QRadar offense field value (or a transformation or combination of offense
field values).

The value should be a [Jinja2 template](http://jinja.pocoo.org/)
and can use any of the available offense fields.

For a list of standard offense  fields, see the
[QRadar offense API documentation](https://www.ibm.com/support/knowledgecenter/SS42VS_7.2.8/com.ibm.qradar.doc/5.1--siem-offenses-GET.html)
(see the Response Description section).

\newpage

In addition to the standard offense fields, the following additional offense 
fields are available:

*  `source_addresses`: The standard `source_address_ids` offense field contains
   a list of address IDs. `source_addresses` contains a list of the actual
   address objects. This is an example source address object:

   ```json
   {
       "last_event_flow_seen": 1535635649675,
       "network": "other",
       "source_ip": "127.0.0.1",
       "first_event_flow_seen": 1529529963563,
       "id": 3,
       "magnitude": 0,
       "offense_ids": [4, 5, 6, 9],
       "local_destination_address_ids": [1],
       "domain_id": 0,
       "event_flow_count": 26200
   }
   ```

*  `local_destination_addresses`: The standard `local_destination_address_ids`
   offense field contains a list of address IDs. `local_destination_addresses`
   contains a list of the actual address objects. This is an example local
   destination address object:
   
   ```json
   {
       "last_event_flow_seen": 1535635774974,
       "network": "Net-10-172-192.Net_172_16_0_0",
       "first_event_flow_seen": 1529529632517,
       "id": 1,
       "magnitude": 0,
       "local_destination_ip": "172.31.3.96",
       "source_address_ids": [1, 3, 6, 7, 8, 9],
       "offense_ids": [4, 5, 6, 7],
       "domain_id": 0,
       "event_flow_count": 209708
   }
   ```

*  `offense_type_name`: The `offense_type` standard field is a numeric 
   representation of the offense type (for example, `6`) whereas the `offense_type_name`
   is the actual name for the offense type (for example, `Log Source`).

*  `qradar_url`: This is the absolute URL to the offense summary page for the 
   offense.

**Examples**

*  `QRadar-` prefix followed by the offense ID:

   ```jinja2
   QRadar-{{ offense.id }}
   ```
       
*  Transform offense severity 0-2 to Low, 3-7 to Medium, and 8-10 to 
   High:
   
   ```jinja2
   {{ { 0: "Low", 1: "Medium", 2: "High"}[(offense.severity/10 * 2)|round|int] }}
   ```

*  Create a comma-delimited list of local destination IP addresses:
       
   ```jinja2
   {{ offense.local_destination_addresses|join(', ', attribute='local_destination_ip') }}
   ```
       
   ...or...
   
   ```jinja2
   {{ offense.local_destination_addresses|map(attribute='local_destination_ip')|join(', ') }}
   ```    

*  Get a space-delimiter list of the unique offense IDs from all the source 
   addresses: 

       {{ offense.source_addresses|sum(attribute='offense_ids', start=[])|unique|join(' ') }}

#### External Incident ID

\mbox{}

_External Incident ID_ is required and its value is used as the incident's
source/external ID, but it is not passed as an incident variable. If you need it
in an incident variable, create another mapping with the desired variable name
and the same value that is assigned to _External Incident ID_.

# QRadar Usage

Once you have configured the Everbridge QRadar integration, if you have enabled 
automatic incident creation, then new QRadar offenses that match the incident 
creation filter will automatically result in new Everbridge incidents.

## Manual Everbridge Incident Creation

Additionally, you can manually launch Everbridge incidents from any offense
summary page.

\newpage

1.  Go to the desired offense summary page.

    ![](./assets/qradar-offense-summary.png)

2.  Click the _Create Everbridge Incident_ button in the offense summary 
    toolbar.

    ![](./assets/qradar-offense-summary-button.png)

3.  A new incident will be launched for this offense based on the integration's
    configuration.

    Note that if an Everbridge incident has already been launched for this 
    offense (based on the _External Incident ID_), it will result in an incident
    update rather than a new incident.
    
4.  Once the incident has successfully been launched, you will see a pop-up
    confirming the incident creation.
    
    ![](./assets/qradar-offense-summary-incident-confirmation.png)
    
\newpage    
    
5.  Like the automatic incident creation, the offense will also have a new note
    containing the URL to the Everbridge incident's delivery details page.
    
    ![](./assets/qradar-offense-summary-note.png)


