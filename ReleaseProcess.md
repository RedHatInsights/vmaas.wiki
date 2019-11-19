# How to release VMaaS?

## Summary
- Release versions are always branched from last commit in `master` branch.
- To do most of the branching job run `scripts/new-release.sh` script with version number as first and only argument.
   - Version number has to match `[0-9]+\.[0-9]+` format.
   - Tag `v$VERSION` is created on current commit.
   - New branch `vmaas-$VERSION` and one commit updating release configuration are created.
- Run `git push` command found in the `scripts/new-release.sh` script output.
- In order to stand up new-version while old-version is still running, the ansible playbook relies on an "app_id" to know what it needs to be working with. app_id can be anything, the easiest thing to do is just use a sequence number. As an example - if the last deployed version in environment has app_id=1, for new version just use app_id=2

## Example release of version 0.1
1. Switch to root git directory in `master` branch matching with `origin/master`.
2. Run command:

        $ ./scripts/new-release.sh 0.1

3. There is a push command to run in previous command output:

        $ git push origin vmaas-0.1 && git push origin v0.1

## Example OpenShift deployment of version 0.1
1. Switch to `vmaas-0.1` branch:

        $ git checkout vmaas-0.1

2. Login into target OpenShift instance and project:

        $ oc login ...
        $ oc project ...

3. Run command:

        $ ansible-playbook openshift-deployment.yml --tags up -e app_id=X

- In future, version `vmaas-0.1` branch may get updated with some hotfixes, to rebuild images in OpenShift run:

        $ ansible-playbook openshift-deployment.yml --tags rebuild-images -e app_id=X

## Example OpenShift upgrade from version 0.1 to version 0.2
1. Create the new release:

        $ ./scripts/new-release.sh 0.2

2. Push to Git repo:

        $ git push origin vmaas-0.2 && git push origin v0.2

3. Switch to `vmaas-0.2` branch:

        $ git checkout vmaas-0.2

4. Create duplicated instance in same OpenShift project:

        $ ansible-playbook openshift-deployment.yml --tags upgrade-start -e app_id=2 

5. Ansible playbook creates public routes to manage this new instance and fill it with data [ReposcanApi](https://github.com/RedHatInsights/vmaas/wiki/ReposcanApi).

6. Once the new instance is ready finish the upgrade:

        $ ansible-playbook openshift-deployment.yml --tags upgrade-finish -e app_id=2 

7. **IMPORTANT: Change configuration of ALL [Vulnerability Engine](https://github.com/RedHatInsights/vulnerability-engine) services to use newly deployed version. Also trigger system re-evaluation (use internal API of vmaas-sync service) to check if there are any updated repos (compared to previous VMaaS version).**

8. Once the new version is running fine for some time, permanently delete the old instance:

        $ ansible-playbook openshift-deployment.yml --tags upgrade-cleanup -e app_id=2 

This command points currently used public routes to the new instance and deletes the old instance.

Note: In case when new release contains routes not present in old release, these routes need to be created manually.

## Deleting OpenShift deployment

_**NOTE: THIS DELETES EVERYTHING IN YOUR PROJECT - DO NOT DO THIS unless you are REALLY SURE it's what you want to do!**_

        $ ansible-playbook openshift-deployment.yml --tags down -e app_id=X

## OpenShift additional configuration
- HAProxy timeout increase (prevents HTTP 504 Gateway Timeout errors)

        $ oc annotate route webapp --overwrite haproxy.router.openshift.io/timeout=300s
