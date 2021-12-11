# Background and History
**What are the historical and technical underpinnings of your topic? What has gone before?  Discuss major categories of your topic and provide some historical context for each of them.  For instance, if you have a cryptographic element of your topic you may wish to discuss key cryptographic milestones that have bearing on your project.  Make sure to refer to your sources in this document.  What existing technology does your project rely on and who is currently doing similar work?**

## CCDC Background
The Collegiate Cyber Defense Competition was established in 2004 by the University of Texas and the Center for Infrastructure Assurance and Security, with the first competition being held in the spring of 2005.  it was intended to provide a template for any educational institution to build a cyber security experience, to provide structure to allow for competition across all sizes of schools, and to motivate more educational institutions to offer students opportunities in cyber security experiences.  Since 2004 CCDC has grown to a national competition across 9 regions, each running a regional competition to determine a school to send to the national competition.  

## Ansible Background
For my role in creating the NECCDC environment, I will be using ansible heavily in order to automate deployment and configuration of team environments.  Ansible is an open source automation tool allowing for centralized remote bulk configuration of unix systems.  It was created in 2012 by Michael DeHaan, who was looking for a way to have one tool that allows for one platform that can automate almost any task on a unix system in an easy and scalable way.  One of the goals was to make Ansible easy to learn (lol) while still being extremely powerful, which is why the playbook system was created.  This allows for a prgramming based approach that relies less on syntax and can utilize multiple different programming languages.  Since Ansible is SSH based, it can work on a wide variety of unix based systems and is simple to set up remote management.  We will be using Ansible to set up and configure many of the hosts and services for the project.  

## Wazuh Background
Another service I will be implementing for the project is Wazuh, an open source security platform based off OSSEC, another open source security platform.  Wazuh uses an OSSEC agent deployed on hosts that it monitors, and uses a custom elastic stack for data aggregation and visualization.  Wazuh was origionally created in 2015 as a fork of OSSEC, since OSSEC had not been updated to keep up with new security features, and the project had primarily just been maintained in the same state for years.  Wazuh was intended to bring new modern security features to OSSEC, adding a number of features including scalability and reliability improvements, cloud integration, elastic stack integration, and improved deployment and configuration capabilities.  We will be implementing Wazuh for teams to utilize for the SOC portion of the competition.

## Sources: 
* https://www.nationalccdc.org/index.php/competition/about-ccdc/history
* https://www.ansible.com/overview/how-ansible-works
* https://web.archive.org/web/20121114031927/http://www.coloandcloud.com/editorial/an-interview-with-ansible-author-michael-dehaan/
* https://wazuh.com/migrating-from-ossec/
