# How to release VMaaS?

## Summary
- Release versions are always branched from last commit in `master` branch.
- To do most of the branching job run `scripts/new-release.sh` script with version number as first and only argument.
   - Version number has to match `[0-9]+\.[0-9]+` format.
   - Tag `v$VERSION` is created on current commit.
   - New branch `vmaas-$VERSION` and one commit updating release configuration are created.
- Run `git push` command found in the `scripts/new-release.sh` script output.

## Example release of version 0.1
1. Switch to root git directory in `master` branch matching with `origin/master`.
2. Run command:

        $ ./scripts/new-release.sh 0.1

3. There is a push command to run in previous command output:

        $ git push origin vmaas-0.1 && git push origin v0.1

4. Images with tag `0.1` will be automatically built and pushed to Docker Hub (https://hub.docker.com/u/vmaas/).
   - Future pushes into `vmaas-0.1` branch will rebuild these images.

## Example OpenShift deployment of version 0.1
1. Make sure images with tag `0.1` are already pushed to Docker Hub (https://hub.docker.com/u/vmaas/).
2. Switch to `vmaas-0.1` branch:

        $ git checkout vmaas-0.1

3. Login into target OpenShift instance and project:

        $ oc login ...
        $ oc project ...

4. Run command:

        $ ansible-playbook openshift-deployment.yml --tags up

- In future, version `0.1` may get updated with some hotfixes and images rebuilt. Images already deployed in OpenShift instance may not get updated from Docker Hub automatically by default, to update them manually run:

        $ ansible-playbook openshift-deployment.yml --tags update-images

## Example OpenShift upgrade from version 0.1 to version 0.2
1. Create the new release:

        $ ./scripts/new-release.sh 0.2

2. Push to Git repo to get images built and available in Docker Hub:

        $ git push origin vmaas-0.2 && git push origin v0.2

3. Switch to `vmaas-0.2` branch:

        $ git checkout vmaas-0.2

4. Create duplicated instance in same OpenShift project:

        $ ansible-playbook openshift-deployment.yml --tags upgrade-start

5. Ansible playbook creates public routes to manage this new instance and fill it with data.

6. Once the new instance is ready finish the upgrade:

        $ ansible-playbook openshift-deployment.yml --tags upgrade-finish

This command points currently used public routes to the new instance and deletes the old instance.

Note: In case when new release contains routes not present in old release, these routes need to be created manually.

## Deleting current OpenShift deployment

        $ ansible-playbook openshift-deployment.yml --tags down

## OpenShift additional configuration
- HAProxy timeout increase (prevents HTTP 504 Gateway Timeout errors)

        $ oc annotate route webapp --overwrite haproxy.router.openshift.io/timeout=300s
