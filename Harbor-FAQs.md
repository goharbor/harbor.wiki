# Installation
 
1>When install Harbor it report follow Error:

`Traceback (most recent call last):
  File "./prepare", line 110, in <module>
    validate(rcp, args)
  File "./prepare", line 31, in validate
    raise Exception("Error: The path for certificate: %s is invalid" % cert_path)
Exception: Error: The path for certificate: /data/cert/server.crt is invalid`

**Root cause:**
This error was caused by when you enable https on harbor.cfg but don't have "/data" directory and create the harbor server ca certificate and server certificate

**Solution:**
Make sure you have a /data directory and follow the step in [enable https](https://github.com/vmware/harbor/blob/master/docs/configure_https.md)

2>Does Harbor Support HA

Harbor currently does not publicly support HA. But there are some discussions in the community to setup Harbor HA without modify Harbor code.

https://github.com/vmware/harbor/issues/2691

https://github.com/vmware/harbor/pull/2621

https://github.com/vmware/harbor/issues/2171

3>How to customize the port that Harbor listens on?

[**A**] Please refer to the [installation guide](https://github.com/vmware/harbor/blob/master/docs/installation_guide.md#configuring-harbor-listening-on-a-customized-port).


4> How to initialized Harbor DB when use external database.

Please refer [load-harbor-db-schema](https://github.com/vmware/harbor/blob/master/docs/high_availability_installation_guide.md#load-harbor-db-schema)

# Usage

## Replication
1>What happens if I update a same name image to Harbor with replication enabled?

[**A**] It will overwrite the images both on the source and destination Harbor server

2>Got `504 Gateway Time-out` error when replicating big images.

[**A**] Please refer to issue [3446](https://github.com/vmware/harbor/issues/3446).


## Vulnerability scan

1> Can I use the scan functionality when Harbor has no internet access?

[**A**] You can but you need to manually update the vulnerability database. please refer to this wiki: [Import Clair vulnerability data](https://github.com/vmware/harbor/blob/master/docs/import_vulnerability_data.md)

## Pulling and pushing images
1> Why can not push image 192.168.0.1/hello-world:latest to Harbor?

[**A**] At least two namespaces are needed for repository name in Harbor, so tag the image as 192.168.0.1/project_name/hello-world:latest should fix this. (Create the project on the web page first) 

## API
1> how to access Harbor API.
[**A**] First you need to get a token
curl -i -k -u admin:Harbor12345 https://10.192.212.107/service/token?account=admin\&service=harbor-registry\&scope=repository:library/mysql/5.6.35:pull,push

possible stop include pull,*, push

Then you can use token to issue registry API( You can refer the registry official document for the api list)

curl -k -v -H "Content-Type: application/json" -H "Authorization:  Bearer longlongtokenxxxxx“ -X GET https://10.192.212.107/v2/library/mysql/5.6.35/manifests/latest