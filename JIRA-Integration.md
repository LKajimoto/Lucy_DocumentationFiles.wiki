---
title: Everbridge - JIRA Integration Admin Guide
author: Everbridge
version: 1.0.0
date: May 2018
titlepage: true
---

\newpage

# History

| Version | Date    | Notes                                                                   |
| ------- | ------- | ----------------------------------------------------------------------- |
| 1.0.0   | 05/2018 | Initial release                                                         |

\newpage

# Overview

Everbridge’s integration for JIRA allows you to utilize the power of an Enterprise Incident Response Automation solution. The solution provides IT workforce on-call schedule management, multi-modal targeted notifications, automated escalation, 1-click smart conferencing, 1-click ChatOps channel, and automated remediation workflow execution, to help to engage the right staff and resolve the incidents created in BMC Remedy. Turn your Remedy instance into an incident management and response automation system for consistent, predictable, and shorter incident resolution times.

The JIRA Smart Orchestration integration discovers and pulls records at a pre-configurable frequency. Once the integration is defined, the Smart Orchestration for JIRA pulls newly submitted and updated records, using JIRA's REST API, and translates them into Everbridge Incidents, based on defined criteria, which are viewable in the Everbridge Incident Communications module.  

# Prerequisites

## Everbridge Prerequisites

This integration requires an Everbridge product license and IT Alerting module license.

## JIRA Prerequisites

The following are the JIRA prerequisites:

* Jira Software 6.4.9+

* Jira Software 7.0.0+

* Jira Service Desk 7.1.0+

\newpage

# Everbridge Configuration

The Everbridge JIRA integration provides the ability to launch one or more Everbridge incident templates or scenarios when an incident is created in JIRA, update the Everbridge incident when the JIRA incident changes, close the Everbridge incident when the JIRA incident is closed, and add a link in the JIRA incident to the Everbridge delivery details page. There are conditions on both the JIRA and Everbridge sides to allow finer-grained control over the types of JIRA incidents that will launch Everbridge incidents and the variables that are sent to the Everbridge incident templates and scenarios.

## Incident Template Selection

In this example, we use a basic incident template with a few custom template variables. This assumes that you have an existing incident template in mind to use for this integration. If you need to create an incident template, refer to the Everbridge _Incident Management User Guide_ for more details.

1.  Within your organization in Everbridge, select _Templates_ from the
    _Incidents_ tab.

    ![](./assets/everbridge-templates.png)
    
\newpage
2.  Choose a template that you want to integrate with JIRA. This
    template must be in the _ITA_ category and it also must be in _Live_ (not
    _Draft_) status. For the selected template, click the Pencil icon. In our
    example, _JIRA High Priority_ was selected.

    ![](./assets/everbridge-incident-template.png)

\newpage

3.  Make note of the template variables for your template, including their names
    and data types. In the JIRA configuration, you will map the JIRA incident fields to these Everbridge template variables, so the
    names and data must match.

    For example, we have the following fields all defined as type _Textbox_: 
    
    * Priority
    * Status
    * Jira Key
    * Description
    
## Webhook Configuration

Continuing our example, we will create an Agent that will launch our incident
template for all JIRA incidents of high _Priority_. Note
that you can use multiple conditions in order to meet the needs of your business
processes; some common conditions are to only launch incidents for a specific
incident type and/or to restrict Everbridge incidents to a set of
severities/priorities.

1.  From the _Settings_ tab, click _Everbridge Open_.

    ![](./assets/everbridge-open.png)
 
 \newpage
 
2.  From the left-hand navigation pane, click _iPaaS_ and then click _JIRA Service Desk_.

    ![](./assets/everbridge-ipass-jira-service-desk.png)
 \newpage
 
3.  Click _New Agent_, type **JIRA Integration** as the name, leave the status as
    _Enabled_, change the _Retry Count_ to 0, make note of the _API Key_ value for later, and click _Save_.

    ![](./assets/everbridge-new-agent.png)
\newpage

4.  Click the Pencil icon next to the agent name, **JIRA Integration**, from the agent list, and click _New Condition_.

5.  Set the name to _High Priority_, choose the incident template from
    the _Scenario or template_ field, set the _If information has_ section to
    _Priority_ : _Equals_ : _High_, leave the rest of the radio
    buttons as they are, and click _Save_.

    ![](./assets/everbridge-new-condition.png)
\newpage

# JIRA Integration Configuration

## User Access

In order for Everbridge Smart Orchestration platform to integrate with JIRA, provide the following information to your Field Services Representative:

* JIRA REST URL: e.g https://everbridge-ita.atlassian.net/rest/api/latest/
* JIRA Admin User: This user must be a member of the jira-administrators and jira-developer groups.
* JIRA Admin password: ********      

# JIRA Additional Configuration

## Custom Everbridge URL Field

The Everbridge JIRA integration uses a custom incident field for
storing a link in JIRA back to the delivery details for the incident
triggered on the Everbridge side. This should be named _Everbridge Incident Details_.

* When a new incident triggers an Everbridge incident, the _Everbridge Incident Details_ field will contain a
    link.

    ![](./assets/everbridge_url-after-populating.png)
\newpage

8.  When you click this link, you should see a page similar to the following (no
    authentication required):

    ![](./assets/everbridge-delivery-details.png)
