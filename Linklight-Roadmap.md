# Summary

Background information:  The current 2 x Cisco CSR router lab (defined by rtr1 and rtr2) is considered the "networking workshop".  Keep in mind there is **multiple** parallel projects going on.  Most likely a feature request or idea you might have is already covered by one of the following projects that is ongoing.  If you want to sign up to help please email ansible-network@redhat.com with your github handle.  We would appreciate the help!

# Q/A Testing

Everytime a PR (pull request) is made into master (main branch) [@IPvSean](https://github.com/ipvsean) tests the workshop.  His current testing schema is->

1. Provision 2 student Workshop with Ansible Engine
   1. Run ansible-playbook Exercise 1.2
   2. Run ansible-playbook Exercise 1.3
   3. Run ansible-playbook Exercise 1.4
   4. Ping from ansible to host1 (make sure successful)
2. Provision 1 student Workshop with Ansible Tower (
   1. Test reachability between Ansible control node and rtrs

# New Linklight Workshops

## Table of Contents

- [networking_v2](#networking_v2)
- [f5 workshop](#f5_workshop)
- [arista workshop](#arista_workshop)
- [nested workshop](#nested_workshop)
- [Automated Workshop Testing](#Automated_Workshop_Testing)

## networking_v2

This is a 4 router design that is close to design of the current workshop.  Goal is to replace the 2 x rtr design and deprecate the "default networking workshop".  There will be two modes->
* all_cisco (4 x Cisco CSR)
* multivendor (2 x Cisco CSR, 2 x Juniper vMX)

### networking_v2 roadmap

Pilot Class: [@gdykeman](https://github.com/gdykeman) and [@termlen0](https://github.com/termlen0) will pilot a class early June (probably week of June 4th, 2018).

Project Tracker: https://github.com/network-automation/linklight/projects/1


## f5 workshop

TBD, high priority

### f5 workshop roadmap

TBD

## arista workshop

TBD, working with Arista right now to make sure they have resources assigned to this.  There is high demand in the Ohio, USA region for workshops, but we need to make sure we are aligned holistically to make sure we meet the needs worldwide.  

### arista workshop roadmap

TBD

## nested workshop

High level goal is 2 leaf, 2 spine Clos topology that also allows layer2.  Nested virtualization with KVM would be used.  This would potentially deprecate native AWS workshops... although might be used in parallel.  This is planned for later summer, early fall.  We would like to demo this for Ansiblefest 2018 (October 2,3 in Austin).

[@victorock](https://github.com/victorock) has working code that will be the basis of this workshop already open sourced on his github https://github.com/victorock/ansible-devops/

### nested workshop roadmap

TBD

## Automated Workshop Testing

TBD, want to leverage all the hard work [@rcarrillocruz](https://github.com/rcarrillocruz) and [@gundalow](https://github.com/gundalow) are working on for testing modules, and test the workshops themselves so no more manually testing is taking place.  Obviously human-readable exercises still need humans to make sure they make sense, but the provisioner & exercises can be tested.

## AWT Roadmap

TBD

