---


copyright:
  years: 2020, 2026
lastupdated: "2026-12-02"

keywords: satellite, hybrid, multicloud, release notes, changes, IBM Cloud satellite, updates, storage templates, connector agent

subcollection: satellite

content-type: release-note

---

{{site.data.keyword.attribute-definition-list}}


# {{site.data.keyword.satellitelong_notm}} release notes
{: #satellite-relnotes}

Review the latest changes to the {{site.data.keyword.satellitelong_notm}} documentation, including storage template updates, connector agent versions, and new features.
{: shortdesc}

## December 2026
{: #satellite-dec26}

### 02 December 2026
{: #satellite-dec0226}
{: release-note}

New! Chennai location
:   You can now create Red Hat CoreOS enabled {{site.data.keyword.satelliteshort}} locations that are managed from the **Chennai** (`che`, `in-che`) [{{site.data.keyword.cloud_notm}} region](/docs/satellite?topic=satellite-sat-regions). Only Red Hat CoreOS enabled locations are supported in the Chennai region. For the outbound connectivity requirements, see [CoreOS enabled locations in Chennai](/docs/satellite?topic=satellite-reqs-host-rhcos-outbound-che) and [CoreOS enabled locations with reduced firewall in Chennai](/docs/satellite?topic=satellite-req-minimum-outbound-che).

## November 2026
{: #satellite-nov26}

### 03 November 2026
{: #satellite-nov0326}
{: release-note}

Satellite Connector agent image version `1.2.15`.
:   For more information, see the [change log](/docs/satellite?topic=satellite-cl-connector-agent-image) and [Running a Connector agent](/docs/satellite?topic=satellite-run-agent-locally#pull-agent-image).

## October 2026
{: #satellite-oct26}


### 09 October 2026
{: #satellite-oct0926}
{: release-note}

Satellite Connector agent image version `1.2.14`.
:   For more information, see the [change log](/docs/satellite?topic=satellite-cl-connector-agent-image) and [Running a Connector agent](/docs/satellite?topic=satellite-run-agent-locally#pull-agent-image).

### 07 October 2026
{: #satellite-oct0726}
{: release-note}

Deprecation of RHEL-only location creation.
:   Creation of new RHEL-only (non-Red Hat CoreOS enabled) {{site.data.keyword.satellitelong_notm}} locations is deprecated. After 30 days, creating a new RHEL hosts only location will no longer be supported. All newly created locations will be Red Hat CoreOS enabled by default. Existing RHEL hosts only locations are not affected. For more information, see [Deprecation of RHEL-only location creation](/docs/satellite?topic=satellite-satellite-rhel-only-deprecation-notice).

## September 2026
{: #satellite-sep26}


### 16 September 2026
{: #satellite-sep1626}
{: release-note}

Satellite Connector agent image version `1.2.13`.
:   For more information, see the [change log](/docs/satellite?topic=satellite-cl-connector-agent-image) and [Running a Connector agent](/docs/satellite?topic=satellite-run-agent-locally#pull-agent-image).

## August 2026
{: #satellite-aug26}


### 31 August 2026
{: #satellite-aug3126}
{: release-note}

Satellite Connector agent image version `1.2.12`.
:   For more information, see the [change log](/docs/satellite?topic=satellite-cl-connector-agent-image) and [Running a Connector agent](/docs/satellite?topic=satellite-run-agent-locally#pull-agent-image).

### 19 August 2026
{: #satellite-aug1926}
{: release-note}

Satellite Connector agent image version `1.2.11`.
:   For more information, see the [change log](/docs/satellite?topic=satellite-cl-connector-agent-image) and [Running a Connector agent](/docs/satellite?topic=satellite-run-agent-locally#pull-agent-image).

### 12 August 2026
{: #satellite-aug1226}
{: release-note}

Satellite Connector agent image version `1.2.10`.
:   For more information, see the [change log](/docs/satellite?topic=satellite-cl-connector-agent-image) and [Running a Connector agent](/docs/satellite?topic=satellite-run-agent-locally#pull-agent-image).

## July 2026
{: #satellite-jul26}


### 09 July 2026
{: #satellite-jul0926}
{: release-note}

Satellite Connector agent image version `1.2.9`.
:   For more information, see the [change log](/docs/satellite?topic=satellite-cl-connector-agent-image) and [Running a Connector agent](/docs/satellite?topic=satellite-run-agent-locally#pull-agent-image).

### 08 July 2026
{: #satellite-jul0826}
{: release-note}

Satellite Connector agent image version `1.2.8`.
:   For more information, see the [change log](/docs/satellite?topic=satellite-cl-connector-agent-image) and [Running a Connector agent](/docs/satellite?topic=satellite-run-agent-locally#pull-agent-image).

## June 2026
{: #satellite-jun26}

### 02 June 2026
{: #satellite-jun0226}
{: release-note}

Satellite Connector agent image version `1.2.7`.
:   For more information, see the [change log](/docs/satellite?topic=satellite-cl-connector-agent-image) and [Running a Connector agent](/docs/satellite?topic=satellite-run-agent-locally#pull-agent-image).

{{site.data.keyword.satelliteshort}} storage template patch updates are available.
:   You can update your {{site.data.keyword.satelliteshort}} storage configurations and assignments to the latest patch from the [{{site.data.keyword.satelliteshort}} console](https://cloud.ibm.com/satellite/locations){: external}, or by running the  command. For more information, see [Which storage templates are available?](/docs/satellite?topic=satellite-storage-template-ov#storage-template-ov-providers) and the [CLI reference](/docs/satellite?topic=satellite-satellite-cli-reference#storage-config-patch-cli).



## April 2026
{: #satellite-apr26}



### 30 April 2026
{: #satellite-apr3026}
{: release-note}

Satellite Connector agent image version `1.2.6`.
:   For more information, see the [change log](/docs/satellite?topic=satellite-cl-connector-agent-image) and [Running a Connector agent](/docs/satellite?topic=satellite-run-agent-locally#pull-agent-image).

Satellite Connector agent for Windows version `1.2.2`.
:   For more information, see the [change log](/docs/satellite?topic=satellite-cl-connector-windows-agent) and [Updating the agent on Windows](/docs/satellite?topic=satellite-run-agent-locally#update-agent-windows).




## March 2026
{: #satellite-mar26}



### 27 March 2026
{: #satellite-mar2726}
{: release-note}

New! CLI upgrade indicators and console control plane health status for {{site.data.keyword.satelliteshort}} hosts.
:   The CLI and {{site.data.keyword.satelliteshort}} console now surface upgrade indicators for control plane hosts. In the CLI, a `*` symbol in the **Status** column indicates that one or more control plane hosts are at least one patch version behind, and a `‡` symbol indicates that one or more hosts are at least one major or minor version behind. In the console, a new **Control plane health** column in the Locations table displays color-coded status icons, and the Hosts table shows updated status labels: **Action required** (formerly **Warning**) and a new **Replacement required** status. All non-normal host statuses include a tooltip that links to the host update documentation. For more information, see [Identifying control plane hosts that need updating](/docs/satellite?topic=satellite-host-update-location#host-update-identify-cli).

### 20 March 2026
{: #satellite-mar2026}
{: release-note}

{{site.data.keyword.satelliteshort}} storage template patch updates are available.
:   You can update your {{site.data.keyword.satelliteshort}} storage configurations and assignments to the latest patch from the [{{site.data.keyword.satelliteshort}} console](https://cloud.ibm.com/satellite/locations){: external}, or by running the  command. For more information, see [Which storage templates are available?](/docs/satellite?topic=satellite-storage-template-ov#storage-template-ov-providers) and the [CLI reference](/docs/satellite?topic=satellite-satellite-cli-reference#storage-config-patch-cli).


### 10 March 2026
{: #satellite-mar1026}
{: release-note}

Red Hat Enterprise Linux 8 is no longer supported for Location control plane hosts.
:   Update your location to use RHEL 9 control plane hosts as soon as possible. For more information, see the [hosts requirements](/docs/satellite?topic=satellite-host-reqs).



### 03 March 2026
{: #satellite-mar0326}
{: release-note}

{{site.data.keyword.satelliteshort}} storage template patch updates are available.
:   You can update your {{site.data.keyword.satelliteshort}} storage configurations and assignments to the latest patch from the [{{site.data.keyword.satelliteshort}} console](https://cloud.ibm.com/satellite/locations){: external}, or by running the  command. For more information, see [Which storage templates are available?](/docs/satellite?topic=satellite-storage-template-ov#storage-template-ov-providers) and the [CLI reference](/docs/satellite?topic=satellite-satellite-cli-reference#storage-config-patch-cli).


## February 2026
{: #satellite-feb26}

### 18 February 2026
{: #satellite-feb1826}
{: release-note}

{{site.data.keyword.satelliteshort}} storage template patch updates are available.
:   You can update your {{site.data.keyword.satelliteshort}} storage configurations and assignments to the latest patch from the [{{site.data.keyword.satelliteshort}} console](https://cloud.ibm.com/satellite/locations){: external}, or by running the  command. For more information, see [Which storage templates are available?](/docs/satellite?topic=satellite-storage-template-ov#storage-template-ov-providers) and the [CLI reference](/docs/satellite?topic=satellite-satellite-cli-reference#storage-config-patch-cli).


### 10 February 2026
{: #satellite-feb1026}
{: release-note}

Satellite Connector agent image version `1.2.5`.
:   For more information, see the [change log](/docs/satellite?topic=satellite-cl-connector-agent-image) and [Running a Connector agent](/docs/satellite?topic=satellite-run-agent-locally#pull-agent-image).


## January 2026
{: #satellite-jan26}



### 23 January 2026
{: #satellite-jan2326}
{: release-note}

{{site.data.keyword.satelliteshort}} storage template patch updates are available.
:   You can update your {{site.data.keyword.satelliteshort}} storage configurations and assignments to the latest patch from the [{{site.data.keyword.satelliteshort}} console](https://cloud.ibm.com/satellite/locations){: external}, or by running the  command. For more information, see [Which storage templates are available?](/docs/satellite?topic=satellite-storage-template-ov#storage-template-ov-providers) and the [CLI reference](/docs/satellite?topic=satellite-satellite-cli-reference#storage-config-patch-cli).

## December 2025
{: #satellite-dec25}

### 12 December 2025
{: #satellite-dec1225}
{: release-note}

New! RHEL 9 control plane host support for CoreOS-enabled locations.
:   You can now use RHEL 9 hosts in your location control plane in CoreOS-enabled locations. For more information, see [Attaching hosts](/docs/satellite?topic=satellite-setup-control-plane).

### 02 December 2025
{: #satellite-dec0125}
{: release-note}

Satellite Connector agent image version `1.2.4`.
:   For more information, see the [change log](/docs/satellite?topic=satellite-cl-connector-agent-image) and [Running a Connector agent](/docs/satellite?topic=satellite-run-agent-locally#pull-agent-image).

## September 2025
{: #satellite-sep25}

### 16 September 2025
{: #satellite-sep1625}
{: release-note}

Satellite Connector agent for Windows version `1.2.1`.
:   For more information, see the [change log](/docs/satellite?topic=satellite-cl-connector-windows-agent) and [Updating the agent on Windows](/docs/satellite?topic=satellite-run-agent-locally#update-agent-windows).

### 05 September 2025
{: #satellite-sep0525}
{: release-note}

{{site.data.keyword.satelliteshort}} storage template patch updates are available.
:   You can update your {{site.data.keyword.satelliteshort}} storage configurations and assignments to the latest patch from the [{{site.data.keyword.satelliteshort}} console](https://cloud.ibm.com/satellite/locations){: external}, or by running the  command. For more information, see [Which storage templates are available?](/docs/satellite?topic=satellite-storage-template-ov#storage-template-ov-providers) and the [CLI reference](/docs/satellite?topic=satellite-satellite-cli-reference#storage-config-patch-cli).

## July 2025
{: #satellite-july25}

### 28 June 2025
{: #satellite-june2825}
{: release-note}

Satellite Connector agent image version `1.2.3`.
:   For more information, see the [change log](/docs/satellite?topic=satellite-cl-connector-agent-image) and [Running a Connector agent](/docs/satellite?topic=satellite-run-agent-locally#pull-agent-image).

### 15 July 2025
{: #satellite-july1525}
{: release-note}

New! RHEL 9 control plane host support for non CoreOS-enabled locations.
:   You can now use RHEL 9 hosts in your location control plane in non-CoreOS-enabled locations. For more information, see [Attaching hosts](/docs/satellite?topic=satellite-setup-control-plane).

## June 2025
{: #satellite-june25}

### 26 June 2025
{: #satellite-june2625}
{: release-note}

Satellite Connector agent image version `1.2.2`.
:   For more information, see the [change log](/docs/satellite?topic=satellite-cl-connector-agent-image) and [Running a Connector agent](/docs/satellite?topic=satellite-run-agent-locally#pull-agent-image).

### 24 June 2025
{: #satellite-june2425}
{: release-note}

{{site.data.keyword.satelliteshort}} storage template patch updates are available.
:   You can update your {{site.data.keyword.satelliteshort}} storage configurations and assignments to the latest patch from the [{{site.data.keyword.satelliteshort}} console](https://cloud.ibm.com/satellite/locations){: external}, or by running the  command. For more information, see [Which storage templates are available?](/docs/satellite?topic=satellite-storage-template-ov#storage-template-ov-providers) and the [CLI reference](/docs/satellite?topic=satellite-satellite-cli-reference#storage-config-patch-cli).

## April 2025
{: #satellite-apr25}

### 28 April 2025
{: #satellite-apr2825}
{: release-note}

Connector agent for Windows version `1.2.0`.
:   For more information, see the [change log](/docs/satellite?topic=satellite-cl-connector-windows-agent) and [Updating the agent on Windows](/docs/satellite?topic=satellite-run-agent-locally#update-agent-windows).

### 02 April 2025
{: #satellite-apr0225}
{: release-note}

Updated list of [supported managed services](/docs/satellite?topic=satellite-managed-services).
:   {{site.data.keyword.keymanagementservicefull_notm}}, {{site.data.keyword.messagehub_full}}, and {{site.data.keyword.cloud_notm}} Databases (ICD) managed services are no longer supported.



## March 2025
{: #satellite-mar25}

### 27 March 2025
{: #satellite-mar2725}
{: release-note}

Satellite Connector agent image version `1.2.1`.
:   For more information, see the [change log](/docs/satellite?topic=satellite-cl-connector-agent-image) and [Running a Connector agent](/docs/satellite?topic=satellite-run-agent-locally#pull-agent-image).

## January 2025
{: #satellite-jan25}

### 28 January 2025
{: #satellite-jan2825}
{: release-note}

Connector agent for Windows version `1.1.8`.
:   For more information, see the [change log](/docs/satellite?topic=satellite-cl-connector-windows-agent) and [Updating the agent on Windows](/docs/satellite?topic=satellite-run-agent-locally#update-agent-windows).

### 16 January 2025
{: #satellite-jan1625}
{: release-note}

Satellite Connector agent image version `1.2.0`.
:   For more information, see the [change log](/docs/satellite?topic=satellite-cl-connector-agent-image) and [Running a Connector agent](/docs/satellite?topic=satellite-run-agent-locally#pull-agent-image).

## December 2024
{: #satellite-december24}

### 13 December 2024
{: #satellite-13december24}
{: release-note}

{{site.data.keyword.satelliteshort}} storage template patch updates are available.
:   You can update your {{site.data.keyword.satelliteshort}} storage configurations and assignments to the latest patch from the [{{site.data.keyword.satelliteshort}} console](https://cloud.ibm.com/satellite/locations){: external}, or by running the `ibmcloud sat storage config patch` command. For more information, see [Which storage templates are available?](/docs/satellite?topic=satellite-storage-template-ov#storage-template-ov-providers) and the [CLI reference](/docs/satellite?topic=satellite-satellite-cli-reference#storage-config-patch-cli).

## November 2024
{: #satellite-nov24}

### 19 November 2024
{: #satellite-nov1924}
{: release-note}


CLI version `1.0.674` is available.
:   For more information, see [Updating the CLI](/docs/satellite?topic=satellite-cli-update) and the [CLI change log](/docs/openshift?topic=openshift-cs_cli_changelog).

### 12 November 2024
{: #satellite-nov1224}
{: release-note}

Connector agent for Windows version `1.1.7`.
:   For more information, see the [change log](/docs/satellite?topic=satellite-cl-connector-windows-agent) and [Updating the agent on Windows](/docs/satellite?topic=satellite-run-agent-locally#update-agent-windows).


## October 2024
{: #satellite-oct24}

### 15 October 2024
{: #satellite-oct1524}
{: release-note}

Satellite Connector agent image version `1.1.9`.
:   For more information, see the [change log](/docs/satellite?topic=satellite-cl-connector-agent-image) and [Running a Connector agent](/docs/satellite?topic=satellite-run-agent-locally#pull-agent-image).

Connector agent for Windows version `1.1.6`.
:   For more information, see the [change log](/docs/satellite?topic=satellite-cl-connector-windows-agent) and [Updating the agent on Windows](/docs/satellite?topic=satellite-run-agent-locally#update-agent-windows).

### 8 October 2024
{: #satellite-oct0824}
{: release-note}

New! Connecting to IBM Cloud via the private network by using Satellite Connector and Direct Link 2.0
:   A new tutorial is available for Direct Link 2.0 users to Connector IBM Cloud via Virtual Private Endpoints (VPE) and Satellite Connector. For more information, see [Connecting to IBM Cloud via the private network by using Satellite Connector and Direct Link 2.0](/docs/satellite?topic=satellite-direct-link-vpe).

### 7 October 2024
{: #satellite-oct0724}
{: release-note}

Satellite Connector agent image version `1.1.8`.
:   For more information, see the [change log](/docs/satellite?topic=satellite-cl-connector-agent-image) and [Running a Connector agent](/docs/satellite?topic=satellite-run-agent-locally#pull-agent-image).


### 2 October 2024
{: #satellite-oct0224}
{: release-note}

{{site.data.keyword.satelliteshort}} storage template patch updates are available.
:   You can update your {{site.data.keyword.satelliteshort}} storage configurations and assignments to the latest patch from the [{{site.data.keyword.satelliteshort}} console](https://cloud.ibm.com/satellite/locations){: external}, or by running the `ibmcloud sat storage config patch` command. For more information, see [Which storage templates are available?](/docs/satellite?topic=satellite-storage-template-ov#storage-template-ov-providers) and the [CLI reference](/docs/satellite?topic=satellite-satellite-cli-reference#storage-config-patch-cli).

## September 2024
{: #satellite-sep24}

### 18 September 2024
{: #satellite-sep1824}
{: release-note}

CLI version `1.0.665` is available.
:   For more information, see [Updating the CLI](/docs/satellite?topic=satellite-cli-update) and the [CLI change log](/docs/openshift?topic=openshift-cs_cli_changelog).

### 10 September 2024
{: #satellite-sep1024}
{: release-note}

CLI version `1.0.657` is available.
:   For more information, see [Updating the CLI](/docs/satellite?topic=satellite-cli-update) and the [CLI change log](/docs/openshift?topic=openshift-cs_cli_changelog).

## August 2024
{: #satellite-august24}

### 23 August 2024
{: #satellite-august2324}
{: release-note}

CLI version `1.0.652` is available.
:   For more information, see [Updating the CLI](/docs/openshift?topic=openshift-cli-update) and the [CLI change log](/docs/openshift?topic=openshift-cs_cli_changelog).

New docs for configuring the agent port for on-cloud endpoints
:   Calls to an on-cloud endpoint from your source application are first directed to the local Connector agent. Before your source application can access the endpoint, however, you must ensure that the endpoint's target port, which the agent is listening on, is accessible to your source application. For more information, see [Configuring the agent port for on-cloud endpoints](/docs/satellite?topic=satellite-connector-create-endpoints&interface=cli#configure-connector-oncloud-port).

## July 2024
{: #satellite-july24}

### 12 July 2024
{: #satellite-july1224}
{: release-note}

CLI version `1.0.638` is available.
:   For more information, see [Updating the CLI](/docs/openshift?topic=openshift-cli-update) and the [CLI change log](/docs/openshift?topic=openshift-cs_cli_changelog).

### 10 July 2024
{: #satellite-july1024}
{: release-note}

CLI version `1.0.635` is available.
:   For more information, see [Updating the CLI](/docs/openshift?topic=openshift-cli-update) and the [CLI change log](/docs/openshift?topic=openshift-cs_cli_changelog).


### 9 July 2024
{: #satellite-july924}
{: release-note}

CLI version `1.0.632` is available.
:   For more information, see [Updating the CLI](/docs/openshift?topic=openshift-cli-update) and the [CLI change log](/docs/openshift?topic=openshift-cs_cli_changelog).

## June 2024
{: #satellite-june24}

### 20 June 2024
{: #satellite-june2024}
{: release-note}

{{site.data.keyword.satelliteshort}} storage template patch updates are available.
:   You can update your {{site.data.keyword.satelliteshort}} storage configurations and assignments to the latest patch from the [{{site.data.keyword.satelliteshort}} console](https://cloud.ibm.com/satellite/locations){: external}, or by running the `ibmcloud sat storage config patch` command. For more information, see [Which storage templates are available?](/docs/satellite?topic=satellite-storage-template-ov#storage-template-ov-providers) and the [CLI reference](/docs/satellite?topic=satellite-satellite-cli-reference#storage-config-patch-cli).

### 17 June 2024
{: #satellite-june1724}
{: release-note}

Connector agent image version `1.1.5`.
:   For more information, see the [change log](/docs/satellite?topic=satellite-cl-connector-agent-image) and [Running a Connector agent](/docs/satellite?topic=satellite-run-agent-locally#pull-agent-image).

CLI version `1.0.628` is available.
:   For more information, see [Updating the CLI](/docs/openshift?topic=openshift-cli-update) and the [CLI change log](/docs/openshift?topic=openshift-cs_cli_changelog).



### 12 June 2024
{: #satellite-june1224}
{: release-note}

Connector agent for Windows version `1.1.5`.
:   For more information, see the [change log](/docs/satellite?topic=satellite-cl-connector-windows-agent) and [Updating the agent on Windows](/docs/satellite?topic=satellite-run-agent-locally#update-agent-windows).

## May 2024
{: #satellite-may24}

### 22 May 2024
{: #satellite-may2224}
{: release-note}

Connector agent for Windows version `1.1.4`.
:   For more information, see the [change log](/docs/satellite?topic=satellite-cl-connector-windows-agent) and [Updating the agent on Windows](/docs/satellite?topic=satellite-run-agent-locally#update-agent-windows).


### 9 May 2024
{: #satellite-may924}
{: release-note}

{{site.data.keyword.satelliteshort}} storage template patch updates are available.
:   You can update your {{site.data.keyword.satelliteshort}} storage configurations and assignments to the latest patch from the [{{site.data.keyword.satelliteshort}} console](https://cloud.ibm.com/satellite/locations){: external}, or by running the `ibmcloud sat storage config patch` command. For more information, see [Which storage templates are available?](/docs/satellite?topic=satellite-storage-template-ov#storage-template-ov-providers) and the [CLI reference](/docs/satellite?topic=satellite-satellite-cli-reference#storage-config-patch-cli).

### 6 May 2024
{: #satellite-may624}
{: release-note}

Connector agent for Windows version `1.1.3`.
:   For more information, see the [change log](/docs/satellite?topic=satellite-cl-connector-windows-agent) and [Updating the agent on Windows](/docs/satellite?topic=satellite-run-agent-locally#update-agent-windows).

Connector agent image version `1.1.5`.
:   For more information, see the [change log](/docs/satellite?topic=satellite-cl-connector-agent-image) and [Running a Connector agent](/docs/satellite?topic=satellite-run-agent-locally#pull-agent-image).

## March 2024
{: #satellite-mar24}

### 7 March 2024
{: #satellite-mar724}
{: release-note}


{{site.data.keyword.satelliteshort}} storage template patch updates are available.
:   You can update your {{site.data.keyword.satelliteshort}} storage configurations and assignments to the latest patch from the [{{site.data.keyword.satelliteshort}} console](https://cloud.ibm.com/satellite/locations){: external}, or by running the `ibmcloud sat storage config patch` command. For more information, see [Which storage templates are available?](/docs/satellite?topic=satellite-storage-template-ov#storage-template-ov-providers) and the [CLI reference](/docs/satellite?topic=satellite-satellite-cli-reference#storage-config-patch-cli).

## February 2024
{: #satellite-feb24}

### 27 February 2024
{: #satellite-feb2724}
{: release-note}

CLI version `1.0.597` is available.
:   For more information, see [Updating the CLI](/docs/openshift?topic=openshift-cli-update) and the [CLI change log](/docs/openshift?topic=openshift-cs_cli_changelog).


### 19 February 2024
{: #satellite-feb1924}
{: release-note}

Connector agent for Windows version `1.1.3`.
:   For more information, see the [change log](/docs/satellite?topic=satellite-cl-connector-windows-agent) and [Updating the agent on Windows](/docs/satellite?topic=satellite-run-agent-locally#update-agent-windows).


Connector agent image version `1.1.4`.
:   For more information, see the [change log](/docs/satellite?topic=satellite-cl-connector-agent-image) and [Running a Connector agent](/docs/satellite?topic=satellite-run-agent-locally#pull-agent-image).

### 16 February 2024
{: #satellite-feb1624}
{: release-note}

{{site.data.keyword.satelliteshort}} storage template patch updates are available.
:   You can update your {{site.data.keyword.satelliteshort}} storage configurations and assignments to the latest patch from the [{{site.data.keyword.satelliteshort}} console](https://cloud.ibm.com/satellite/locations){: external}, or by running the `ibmcloud sat storage config patch` command. For more information, see [Which storage templates are available?](/docs/satellite?topic=satellite-storage-template-ov#storage-template-ov-providers) and the [CLI reference](/docs/satellite?topic=satellite-satellite-cli-reference#storage-config-patch-cli).

### 12 February 2024
{: #satellite-feb1224}
{: release-note}

You can now enable automatic patch updates for your {{site.data.keyword.satelliteshort}} storage assignments and configurations.
:   For more information, see [Storage overview](/docs/satellite?topic=satellite-storage-template-ov) and the `ibmcloud sat storage assignment autopatch` [command](/docs/satellite?topic=satellite-satellite-cli-reference#storage-assignment-autopatch-enable-cli) reference.

### 08 February 2024
{: #satellite-feb0824}
{: release-note}


CLI version `1.0.595` is available.
:   For more information, see [Updating the CLI](/docs/openshift?topic=openshift-cli-update) and the [CLI change log](/docs/openshift?topic=openshift-cs_cli_changelog).

### 02 February 2024
{: #satellite-feb0224}
{: release-note}

Storage template revisions are available.
:   Revisions for the {{site.data.keyword.satelliteshort}} storage templates are available. For more information, see the [Storage template version history](/docs/satellite?topic=satellite-sitemap#sitemap_storage_template_version_history). You can update your configurations and assignments to use the latest revisions in the console, or run the `ibmcloud sat storage config patch` command. For more information, see [the command reference](/docs/satellite?topic=satellite-satellite-cli-reference#storage-config-patch-cli).

## January 2024
{: #satellite-jan24}

### 23 January 2024
{: #satellite-jan2324}
{: release-note}

New! Connector agent for Windows.
:   You can now deploy the Connector agent in Windows environments. For more information, see [Running a Connector agent](/docs/satellite?topic=satellite-run-agent-locally#pull-agent-image).


### 19 January 2024
{: #satellite-jan1924}
{: release-note}

CLI version `1.0.589` is available.
:   For more information, see the [CLI change log](/docs/openshift?topic=openshift-cs_cli_changelog).

### 12 January 2024
{: #satellite-jan1224}
{: release-note}

Connector agent image version `1.1.3`.
:   For more information, see the [change log](/docs/satellite?topic=satellite-cl-connector-agent-image). For more information about running the image, see [Running a Connector agent](/docs/satellite?topic=satellite-run-agent-locally#pull-agent-image).
