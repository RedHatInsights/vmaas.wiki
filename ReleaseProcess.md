# How to release VMaaS?

## Summary
- Create release candidate branch from master, rebase it on top of stable branch and create a PR to stable branch. After it's merged proceed to run deployment playbook.

## Example release of version 0.1
1. Switch to root git directory in `master` branch matching with `origin/master`.
2. Run commands:

        $ git pull
        $ git checkout -b vmaas-0.1-rc
        $ git rebase stable
        $ git push <your fork remote> vmaas-0.1-rc

3. Create a PR to stable branch
4. After all tests are finished and review is done, merge to the stable branch

## Example OpenShift deployment of version 0.1
1. Switch to `stable` branch:

        $ git checkout stable
        $ git pull

2. Login into target OpenShift instance and project:

        $ oc login ...
        $ oc project ...

3. Run command:

        $ ansible-playbook openshift-deployment.yml --tags up -e app_id=X

- In future, version `vmaas-0.1` branch may get updated with some hotfixes, to rebuild images in OpenShift run:

        $ ansible-playbook openshift-deployment.yml --tags rebuild-images -e app_id=X

## Example OpenShift upgrade from version 0.1 to version 0.2
1. Create PR to stable branch and merge as described above.
2. Switch to `stable` branch:

        $ git checkout stable
        $ git pull

3. Create duplicated instance in same OpenShift project:

        $ ansible-playbook openshift-deployment.yml --tags upgrade-start -e app_id=2 

4. Ansible playbook creates public routes to manage this new instance and fill it with data [ReposcanApi](https://github.com/RedHatInsights/vmaas/wiki/ReposcanApi).

5. Once the new instance is ready finish the upgrade:

        $ ansible-playbook openshift-deployment.yml --tags upgrade-finish -e app_id=2 

6. **IMPORTANT: Change configuration of ALL [Vulnerability Engine](https://github.com/RedHatInsights/vulnerability-engine) services to use newly deployed version. Also trigger system re-evaluation (use internal API of vmaas-sync service) to check if there are any updated repos (compared to previous VMaaS version).**

7. Once the new version is running fine for some time, permanently delete the old instance:

        $ ansible-playbook openshift-deployment.yml --tags upgrade-cleanup -e app_id=2 

This command points currently used public routes to the new instance and deletes the old instance.

Note: In case when new release contains routes not present in old release, these routes need to be created manually.

## Deleting OpenShift deployment

_**NOTE: THIS DELETES EVERYTHING IN YOUR PROJECT - DO NOT DO THIS unless you are REALLY SURE it's what you want to do!**_

        $ ansible-playbook openshift-deployment.yml --tags down -e app_id=X

## OpenShift additional configuration
- HAProxy timeout increase (prevents HTTP 504 Gateway Timeout errors)

        $ oc annotate route webapp --overwrite haproxy.router.openshift.io/timeout=300s
