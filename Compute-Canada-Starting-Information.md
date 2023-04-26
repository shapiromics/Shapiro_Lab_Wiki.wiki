# How to get a Compute Canada account?
To get access to Compute Canada, one has to apply for a ‘sponsored’ account, which Jesse needs to approve (as ‘sponsor’). To apply for a new account, follow the steps described here:
https://ccdb.computecanada.ca/me/faq#how_to_sign_up

If you already have an account that you need to modify:
https://ccdb.computecanada.ca/me/faq#duplicate_accounts

Somewhere in the form you need to specify Jesse's Compute Canada Identifier, which he can give you.

# How do I access Compute Canada clusters?
Clusters can be accessed via ssh. When you sign up for an account, you can choose a username and a password (e.g., my username is ‘acuenod’). 

To login to the Béluga cluster (see section below), I type: 
`ssh -Y acuenod@beluga.computecanada.ca`

See https://docs.alliancecan.ca/wiki/SSH for more information

# Which cluster should I use?
There are four all-purpose clusters: Béluga, Cedar, Narval and Graham. These are separate machines and are not connected. However, files can easily be transferred via Globus (see https://docs.alliancecan.ca/wiki/Globus for more detail). 

We have partitions on Béluga and Narval. Narval is the newer one, both can be used interchangeably. We also have limited (default) partitions on Cedar and Graham. You will have access to all of these servers.

See https://docs.alliancecan.ca/wiki/Getting_started#What_resources_are_available? for more information

# Where do I store my files?
When you login for the first time, your home directory is created (sometimes this takes a few hours, if it's not there, try again the next day). 
Your home directory is not entirely empty, but contains symlinks to three locations, namely `scratch`, `projects`, and `nearline`. These locations have different purposes: 

**HOME**: Does not have a lot of quota and is therefore not a good place to store your data. A good use of this location would eg be to store your source code, parameter files and submission scripts. 

**PROJECT**: This is a good place to store relatively static data, but not where you do your actual calculations (i.e. not changed more than once a month). This is regularly back-upped and never purged (It's not good to change these files a lot due to the tape-based backup system). 

**SCRATCH**: This is where you can do calculations and have less static files, but ATTENTION! This location is regularly purged (all content deleted). It therefore makes sense to work here and move the files you want to keep before purging to the PROJECT directory. There will be an E-mail before purging, but I guess it makes sense to set-up regular reminders to transfer files to PROJECT once a month. 

**NEARLINE**: This is for long term storage and the number (but not the size) of files should be limited. An idea would eg be to tar zip finished projects and move them to this location to free the space up from other locations. 

You can check how much space is left where, by typing: 
`diskusage_report`

See https://docs.alliancecan.ca/wiki/Storage_and_file_management for more information

# How do I run a job?
Jobs can be run using sbatch. 

This is a template of a SLURM script header: \
`#!/bin/bash`\
`#SBATCH --time=6:00:00`\
`#SBATCH --cpus-per-task=16`\
`#SBATCH --mem-per-cpu=3984M`\
`#SBATCH --mail-user=aline.cuenod@mail.mcgill.ca`\
`#SBATCH --mail-type=ALL`\
`#SBATCH --account=ctb-shapiro`

The account you specify here is the account where the time and cpu you indicate are being accounted for. You can check priorities of the different accounts by typing: 

`sshare -l -A`

On Narval `ctb-shapiro` is the usual one to use, and on Béluga that would be `def-shapiro-ab`.

See https://github.com/shapiromics/Shapiro_Lab_Wiki/wiki/Compute-Canada-queue-priority and see https://docs.alliancecan.ca/wiki/Running_jobs for more information. 

# Compute Canada vs. Labservers: 

|------------------------|Compute Canada|Forsythia / Jaborosa|
|------------------------|--------------|--------------------|
|Backup|Yes (if stored in right place)|No|
|Computing power|Can be massive, but limited due to quotas|Limited|
|Pre-installed software|A lot\*|None|
|Install custom software| <ul><li>Python based tools can be installed into virtual environments\*\*</li><li>Singularities can be added by us (?)</li><li>Have to contact support for everything else</li><li>We are not supposed to use conda</li></ul>|<ul><li>Easily feasible via conda</li><li>We do not have admin rights, so cannot be globally installed, but in homedir</li></ul>|
|Internet access|No (?)|Yes|


*see https://docs.alliancecan.ca/wiki/Available_software#List_of_globally-installed_modules and https://genpipes.readthedocs.io/en/latest/deploy/access_gp_pre_installed.html#docs-access-gp-pre-installed and https://genpipes.readthedocs.io/en/latest/c3gres/cvmfs_modules.html

** see https://docs.alliancecan.ca/wiki/Python#Creating_and_using_a_virtual_environment
