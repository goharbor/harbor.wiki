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