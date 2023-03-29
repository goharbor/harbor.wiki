1. Set up another local Harbor server (install with offline installer), or any existing local Harbor server with version > 2.2.x and installed with offline installer, please do not install this harbor instance on kubernetes.

2. Log in to the local Harbor server, and create a registry point to the source Harbor

3. Create a replication rule to replicate all helm charts in your project to the local Harbor.

4. After replication, all helm chart files should be found in the /data/chart_storage

5. Add the ca.crt of the local Harbor to the os, so that it could be trusted by current os. it will be used by the following helm command. refer: https://askubuntu.com/questions/73287/how-do-i-install-a-root-certificate

6. Install helm version 3.7.1 or newer version in local env.

```
cd /data/chart_storage/<your project>
helm registry login -u <username> -p <password> <hostname> --insecure 
export HELM_EXPERIMENTAL_OCI=1
find . -name "*.tgz" -exec helm push {} oci://<harbor fqdn>/<projectname>/ \;
```
  7. After all charts are imported, check the chart count matches the count of previous chart files in source Harbor.

  8. Set up a replication rule, replication the oci artifact to source Harbor, need to double-check there is no namespace collision.

  9.  Install the helm chart with oci registry, verify your helm chart work with oci.
```
helm install myrelease oci://<harbor_fqdn>/<project>/<helm reponame> --version <chart version>
```
  10. The new helm chart could be pushed to the source Harbor with this command
```
helm push harbor-1.7.3.tgz  oci://<harbor_fqdn>/<project>/
```

**Question1: Previous helm cli(chart-museum repo) support helm search, how to search helm chart in oci registry?**

The cli helm search is not supported, we could search helm chart in Harbor UI. filter artifact by Type and select "CHART", all helm charts are listed in the current repository.
<img width="1078" alt="chart" src="https://user-images.githubusercontent.com/2696760/228410609-23c26b01-078b-436c-9406-dc3cb1ed57fc.png">

**Question2: Our charts are signed, how to push/verify the provenance file with oci registry?**
The helm push command pushes the provenance file if it exists in the same directory, and the helm pull command could download the provenance file if it is a signed chart. and also you could run helm verify on the chart

```
helm pull oci://<harbor fqdn>/helm-test/harbor --version 1.7.3
# the previous keyring to sign the chart is exported to secring.gpg
helm verify harbor-1.7.3.tgz --keyring=secring.gpg
```
