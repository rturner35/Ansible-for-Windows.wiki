Welcome to the Ansible-for-Windows wiki!

http://docs.ansible.com/ansible/latest/list_of_windows_modules.html

https://www.ansible.com/windows

https://www.ansible.com/vmware

https://marketplace.vmware.com/vsx/solutions/ansible-tower-for-vrealize-automation

Description

The SovLabs Ansible Tower Module for vRealize Automation is a comprehensive end-to-end solution that elegantly combines both platforms, enabling advanced provisioning capabilities from vRealize Automation while simultaneously providing the ability to manage dynamic inventories/grouping using vRA inventory metadata for ongoing day 2 management via Tower.

In a new category of software-defined end-to-end supported and pre-tested vRA integrations by SovLabs, organizations no longer have to deal with cloud management platform integration complexities. Manage your cloud without having to create or maintain workflow orchestration content and without worry of CMP or component upgrades breaking your IT processes.

Ansible Tower Dynamic Inventory support:

Ability to define and filter inventories and groups based on vRA constructs (e.g. tenant, business group, network, deployment name, component name, or any VM property)
Ability to include meta data (vRA properties, deployment and request data, vRA constructs, etc.) for each host
Ability to include existing/previously deployed vRA inventory into Ansible Tower to enable management of vRA deployed inventory via Tower Configurable caching for dynamic inventory (additive caching, cache expiration, page size, etc.)
Multiple vRA/vRO instances and multi-tenant support
Ability to specify individual hosts (--hostname parameter)
Inventoried VMs have a complete list of vRA properties, deployment and request data, vRA constructs, etc., which can be used to dynamically determine which playbooks to run, values to be written into files, etc.
vRA provisioning capabilities:

Ability to create a Tower profile, encompassing the following capabilities:
    •   Can be attached globally to a vRA (composite) blueprint or to an individual VM
        component, with a 1:1 ratio of profile to VM
    •   Executed for VMs being provisioned by vRA in context of blueprint/deployment
    •   User selectable or Administrator pinnable job Template per Blueprint via the
        SovLabs Template Engine Ability to filter on team and project
    •   Ability to pick one or more job templates from Tower inventory
    •   Ability to specify one or more job templates via SovLabs templated definition,
        utilizes template engine to dynamically render based on runtime VM properties
    •   Ability to override credential selection using credentials defined in Tower
    •   Ability to override inventory, default based on job template
    •   Ability to configure machines to limit job template execution to
        (default limits to machines in a given vRA deployment of a composite blueprint)
    •   Ability to supply extra vars, as a JSON or YAML formatted string which
        can include variables given by the user, including answers to survey questions.
        Extra vars can be templated via SovLabs Template Engine.
Supports vSphere and AWS machine types with future support for Azure
Supports single or multi-machine, including nested blueprints
Supports Tower’s ability to execute on multiple VM components at once by injecting and filtering dynamic inventories/groupings for VMs within respective deployment/blueprint during provisioning
General capabilities:

Support for multiple Tower endpoints, inventories and profiles
SovLabs Template Engine allows for static text in combination with dynamic content such as vRA custom properties and/or custom logic
Simple 2-step install and upgrade process
Quick start process: Define Tower endpoint(s), Setup Tower vRA Inventory Profile(s)/Configure in Tower, Setup Tower profile(s) and provision!
Highlights
Advanced Dynamic Inventory capabilities for consumption from both vRealize Automation and Ansible Tower
Self-manage Ansible Tower inventory and job template profiles in vRA and apply to blueprint(s) to customize provisioning processes of VMs deployed with vRealize Automation
Get started with Ansible Tower quickly and start running your job templates as your part of the provisioning process in minutes!
Login to Try

PUBLISHED BY
SovLabs
Request Info

https://marketplace.vmware.com/vsx/solutions/ansible-tower-for-vrealize-automation