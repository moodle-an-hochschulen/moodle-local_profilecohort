moodle-local_profilecohort
==========================

[![Moodle Support](https://img.shields.io/badge/dynamic/regex?url=https%3A%2F%2Fraw.githubusercontent.com%2Fmoodle-an-hochschulen%2Fmoodle-local_profilecohort%2FMOODLE_503_STABLE%2Fversion.php&search=supported%5Cs%2A%3D%5Cs%2A%28%3F%3A%5C%5B%7Carray%5Cs%2A%5C%28%29%5Cs%2A%28%5Cd%290%3F%28%5Cd%2B%29&replace=%241.%242&label=Moodle&color=orange)](#requirements)
[![Moodle Plugin CI](https://github.com/moodle-an-hochschulen/moodle-local_profilecohort/actions/workflows/moodle-plugin-ci.yml/badge.svg?branch=MOODLE_503_STABLE)](https://github.com/moodle-an-hochschulen/moodle-local_profilecohort/actions?query=workflow%3A%22Moodle+Plugin+CI%22+branch%3AMOODLE_503_STABLE)
[![Moodle Marketplace](https://img.shields.io/badge/dynamic/regex?url=https%3A%2F%2Fmarketplace.moodle.com%2Fplugins%2Flocal_profilecohort&search=Installations%3A%5Cs%2A%28%5Cd%2B%29&replace=%241%20sites&label=Moodle%20Marketplace&color=orange)](https://marketplace.moodle.com/plugins/local_profilecohort)
[![CAMP](https://camp-registry.org/badge/local_profilecohort.svg)](https://camp-registry.org/plugin/local_profilecohort.html)
[![MDL Shield](https://img.shields.io/endpoint?url=https%3A%2F%2Fmdlshield.com%2Fapi%2Fbadge%2Flocal_profilecohort)](https://mdlshield.com/plugins/local_profilecohort)
[![License GPL-3.0](https://img.shields.io/github/license/moodle-an-hochschulen/moodle-local_profilecohort?color=lightgrey)](https://github.com/moodle-an-hochschulen/moodle-local_profilecohort/blob/main/COPYING.txt)
[![GitHub contributors](https://img.shields.io/github/contributors/moodle-an-hochschulen/moodle-local_profilecohort)](https://github.com/moodle-an-hochschulen/moodle-local_profilecohort/graphs/contributors)

Moodle plugin which lets admins manage cohort memberships based on users' custom profile fields


Requirements
------------

This plugin requires Moodle 5.3+


Motivation for this plugin
--------------------------

Moodle core provides a mechanim to manually fill cohorts with users (on Site administration -> Users -> Accounts -> Cohorts). This is fine for small Moodle installations where the cohort members don't change too often and where the Moodle admin has plenty of time to update the cohorts.

Now, larger or fragmented Moodle installations may have the need to manage a large number of cohorts which have a large amount of members and which may also change quite often. Managing cohorts by hand in such scenarios is simply unprofessional overkill - even / particularly if you distribute the work among multiple Moodle admins.

On the other hand these large or fragmented Moodle installations might already have some custom user profile fields which can be leveraged to decide which cohort(s) a user should be a member of. This plugin implements a simple solution to manage cohort memberships based on a users' custom profile field.


State of the plugin
-------------------

This plugin is considered feature-complete.

It will be maintained for the time being, but will not receive any substantial improvements or new features anymore. Please consider the more versatile plugin [tool_dynamic_cohorts](https://marketplace.moodle.com/plugins/tool_dynamic_cohorts) by Catalyst IT as an alternative.


Installation
------------

Install the plugin like any other plugin to folder
/local/profilecohort

See http://docs.moodle.org/en/Installing_plugins for details on installing Moodle plugins


Usage & Settings
----------------

After installing the plugin, it does not do anything to Moodle yet.

To configure the plugin and its behaviour, please visit:
Site administration -> Users -> Accounts -> Profile field based cohort membership.

There, you find four tabs:

### 1. View / edit rules

On this tab, you define the rules mapping custom user profile fields to the cohorts the user will be added to.
The defined rules are processed in the order that they are displayed. However, a user matching multiple rules will be added to all the relevant cohorts.

### 2. Add new rule

When you use the plugin for the first time and there are no rules yet, this is the tab you will be shown second.

On this tab, you can add a new rule mapping a custom user profile field's value to a cohort the user will be added to.

If no custom user profile fields have been defined in your Moodle installation yet, you need to define custom user profile fields first on /user/profile/index.php before you can add rules here.

### 3. Cohort members

On this tab, you can see the users who are currently members of the cohorts which are managed by this plugin.

This list is just a simple fill-in for a missing managed cohort members list in Moodle core (see below for details), but is sufficient for checking if the cohorts are filled properly.

### 4. Select cohorts to be managed

When you use the plugin for the first time, this is the tab you will be shown first.

On this tab, you select the cohorts you want this plugin to manage.

Once selected, you will not be able to manually update the members of these cohorts anymore. Furthermore, any users who are currently a member of these cohorts will be removed from the cohorts and the cohorts are then filled from scratch with the users matching the rule(s) you create with this plugin.

If you decide to stop managing a cohort with this plugin and deselect it here, all users who are currently a member of this cohort will keep being a member. Additionally, you will be able to manually update the members of this cohort again.

The same happens if you uninstall the plugin: All cohorts which are managed by the plugin at that time are released, their current members are kept and you will be able to manually update the cohorts again.


Capabilities
------------

This plugin does not add any additional capabilities.


Scheduled Tasks
---------------

This plugin also introduces these additional scheduled tasks:

### \local_profilecohort\task\update_cohorts

This task updates the cohort memberships based on the configured ruleset (see below for details).\
By default, the task is enabled and runs every five minutes.


Message providers
-----------------

This plugin does not add any additional message providers.


Checks API
----------

This plugin does not add any additional checks to the System status page.


CLI tools
---------

This plugin does not provide any additional CLI tools.


Expert settings for config.php
------------------------------

There aren't any expert settings without GUI setting which could be defined in config.php only.


How this plugin works
---------------------

Besides the manual management of cohorts in Moodle core, Moodle is already prepared to let cohorts be managed by plugins. This plugin just leverages this prepared mechanism and marks existing cohorts as managed by local_profilecohort as soon as they are selected to be managed in the plugin.

For adding members to the cohorts, this plugin simply listens for the \core\event\user_loggedin, \core\event\user_loggedinas, \core\event\user_created and \core\event\user_updated events, checks all existing rules and adds the user to the cohorts matching for his custom user profile field values respectively removes him from all managed cohorts which he is already a member but does not match any rules anymore.

Additionally, there is a scheduled task which is used to update the cohorts of all affected users as soon as you create, change or delete any rule in the plugin. Depending on the configuration of your scheduled tasks in Moodle and the cronjob on the Moodle server, there might be a short delay before all user memberships in the cohorts are updated. Nevertheless, any user who logs in before the background task is finished will be updated immediately. If you want to check the plugin's scheduled task, please visit Site Administration -> Server -> Scheduled tasks and search for the "Update cohorts from custom user profile fields" task.


Relation to Totara audiences
----------------------------

There is a long-standing similar (and even more powerful) mechanism in Totara (https://www.totaralms.com/) called "audiences". This plugin was inspired by Totara audiences, but does neither reuse its code nor strive to fully reimplement it for Moodle.


Companion plugin local_cohortrole
---------------------------------

This plugin provides a mapping from custom user profile fields to cohorts. If you are looking for a mapping from custom user profile fields to system roles, you might want to look at local_cohortrole as a companion plugin.

local_cohortrole is maintained by Paul Holden and published on https://marketplace.moodle.com/plugins/local_cohortrole. The development of this plugin and local_cohortrole is not related or synchronized in any way, we just want to recommend it as a solution approach as we are using both plugins in combination in production.


Managed cohorts member list in Moodle Core
------------------------------------------

Unfortunately, Moodle core does not have a members list for managed cohorts. That's why we added this member list to this plugin as a fill-in.

However, we created a Moodle tracker ticket on https://tracker.moodle.org/browse/MDL-58840 which proposes to add a managed cohorts member list to Moodle core.

Please vote for this ticket if you want to have this realized.


Backup & Restore
----------------

This plugin does not store any data which is relevant for / included in backup & restore.


Theme support
-------------

This plugin acts behind the scenes, therefore it should work with all Moodle themes.
This plugin is developed and tested on Moodle Core's Boost theme.
It should also work with Boost child themes, including Moodle Core's Classic theme. However, we can't support any other theme than Boost.


Plugin repositories
-------------------

This plugin is published and regularly updated in the Moodle plugins repository:
https://marketplace.moodle.com/plugins/local_profilecohort

The latest development version can be found on Github:
https://github.com/moodle-an-hochschulen/moodle-local_profilecohort


Deployment recommendations
--------------------------

Please use only the tagged releases of this plugin on your productive Moodle sites. In the Git repository, each official release has a corresponding tag.

The branches of the Git repository, namely main and the MOODLE_xxx_STABLE branches, contain the ongoing development of this plugin. We do our best to keep them in a working and production-ready state, but a commit on these branches may not have passed all automated tests yet or a backported change may contain glitches which have not been spotted yet and which need further fixing. In very rare cases, the history of a branch may even be rewritten by a force-push, which may break your deployment if you simply pull a branch.

If you deploy a tagged release instead, you can be sure that all automated tests have passed and that you deploy exactly the releases which we consider stable.


Bug and problem reports / Support requests
------------------------------------------

This plugin is carefully developed and thoroughly tested, but bugs and problems can always appear.

Please report bugs and problems on Github:
https://github.com/moodle-an-hochschulen/moodle-local_profilecohort/issues

We will do our best to solve your problems, but please note that due to limited resources we can't always provide per-case support.


Security issues
---------------

Security issues are handled in a separate process and must not be reported as public issues. Please see the file SECURITY.md of this plugin for details.


Feature proposals
-----------------

Due to limited resources, the functionality of this plugin is primarily implemented for our own local needs and published as-is to the community. We are aware that members of the community will have other needs and would love to see them solved by this plugin.

Please issue feature proposals on Github:
https://github.com/moodle-an-hochschulen/moodle-local_profilecohort/issues

Please create pull requests on Github:
https://github.com/moodle-an-hochschulen/moodle-local_profilecohort/pulls

We are always interested to read about your feature proposals or even get a pull request from you, but please accept that we can handle your issues only as feature _proposals_ and not as feature _requests_.


Moodle release support
----------------------

Due to limited resources, this plugin is only maintained for the most recent major release of Moodle as well as the most recent LTS release of Moodle. Bugfixes are backported to the LTS release. However, new features and improvements are not necessarily backported to the LTS release.

Apart from these maintained releases, previous versions of this plugin which work in legacy major releases of Moodle are still available as-is without any further updates. The only exception are security fixes, which are backported to more Moodle releases. Please see the file SECURITY.md of this plugin for details.

There may be several weeks after a new major release of Moodle has been published until we can do a compatibility check and fix problems if necessary. If you encounter problems with a new major release of Moodle - or can confirm that this plugin still works with a new major release - please let us know on Github.

If you are running a legacy version of Moodle, but want or need to run the latest version of this plugin, you can get the latest version of the plugin, remove the line starting with $plugin->requires from version.php and use this latest plugin version then on your legacy Moodle. However, please note that you will run this setup completely at your own risk. We can't support this approach in any way and there is an undeniable risk for erratic behavior.


PHP support
-----------

This plugin is developed and primarily tested on the latest PHP version which is supported by the underlying Moodle core release.
In addition, it is automatically tested by Moodle Plugin CI on the older PHP versions which are supported by this Moodle core release.

If you are interested in the details, please have a look at the PHP versions which are tested for each Moodle core release:
https://github.com/moodle-an-hochschulen/moodle-workflows/blob/main/.github/workflows/moodle-plugin-ci.matrix/matrix.json


Upgrading from previous versions
--------------------------------

This plugin should be updatable in a straightforward way, updating from one arbitrary release to another subsequent arbitrary release.

We try to avoid breaking changes as possible. But if they cannot be avoided, they are mentioned in the CHANGES.md files. Thus, please read that file thoroughly when updating the plugin.


Translating this plugin
-----------------------

This Moodle plugin is shipped with an english language pack only. All translations into other languages must be managed through AMOS (https://lang.moodle.org) by what they will become part of Moodle's official language pack.

As the plugin creator, we manage the translation into german for our own local needs on AMOS. Please contribute your translation into all other languages in AMOS where they will be reviewed by the official language pack maintainers for Moodle.


Browser support
---------------

This plugin is mainly developed and tested on Firefox and automatically tested on Chrome.
However, it is expected to work with all browsers which are supported by Moodle core.

If spot any glitch in a particular browser, please raise a ticket on Github with screenshots and steps to reproduce.


Dark mode support
-----------------

This plugin is primarily developed on Moodle Core's light mode.
However, we do spot checks in dark mode as well and try to make sure that the Moodle user experience in dark mode is not impeded by this plugin.

If spot any glitch in dark mode which is caused by this plugin, please raise a ticket on Github with screenshots and steps to reproduce.


Right-to-left support
---------------------

This plugin has not been tested with Moodle's support for right-to-left (RTL) languages.
If you want to use this plugin with a RTL language and it doesn't work as-is, you are free to send us a pull request on Github with modifications.


Moodle Workplace™ support
-------------------------

This plugin has not been tested on [Moodle Workplace™](https://moodle.com/products/workplace).
If you want to use this plugin on Moodle Workplace™ and it doesn't work as-is, you are free to send us a pull request on Github with modifications.


Maintainers
-----------

The plugin is maintained by\
Moodle an Hochschulen e.V.


Copyright
---------

The copyright of this plugin is held by\
Moodle an Hochschulen e.V.

Individual copyrights of individual developers are tracked in PHPDoc comments and Git commits.


Initial copyright
-----------------

This plugin was initially built by\
Davo Smith\
Synergy Learning UK\
www.synergy-learning.com

on behalf of\
Ulm University\
Communication and Information Centre (kiz)

and maintained and published by\
Ulm University\
Communication and Information Centre (kiz)\
Alexander Bias

It was contributed to the Moodle an Hochschulen e.V. plugin catalogue in 2022.


Use of AI coding tools
----------------------

We would like to state that AI coding tools are used in the development and maintenance of this plugin. Their work is not necessarily marked as such, neither in the code nor in the Git commit messages or in the authorship of the Git commits.

However, all code changes, including code which was created or modified by AI coding tools, are reviewed by a human plugin maintainer.


License
-------

This plugin is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version.

This plugin is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU General Public License for more details.

The full text of the license is shipped with this plugin in the file COPYING.txt and is also available on https://www.gnu.org/licenses/gpl-3.0.html.
