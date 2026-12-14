Auditd
======

An Ansible role to install and configure Auditd.

Requirements
------------

Any pre-requisites that may not be covered by Ansible itself or the role should be mentioned here. For instance, if the role uses the EC2 module, it may be a good idea to mention in this section that the boto package is required.

Role Variables
--------------

The default values for the variables are set in [`defaults/main.yml`](defaults/main.yml):

| Variable                | Required | Default   | Comments                                 |
|-------------------------|----------|-----------|------------------------------------------|

Internal variables that generally do not need to be overridden are defined in [`vars/main.yml`](vars/main.yml).

Dependencies
------------

A list of other roles hosted on Galaxy should go here, plus any details in regards to parameters that may need to be set for other roles, or variables that are used from other roles.

Example Playbook
----------------

Including an example of how to use your role (for instance, with variables passed in as parameters) is always nice for users too:

    - hosts: servers
      roles:
         - { role: username.rolename, x: 42 }

License
-------

Apache-2.0

Author Information
------------------

C. Turner
