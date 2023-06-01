We can validate a remote certificate using the `validate` command:

```bash
cert-ripper validate -h
Validate the certificate using the following checks:
1. Check the expiration date
2. Check if the certificate is trusted using the trust store from the host machine
3. Check if the certificate is not part of a revocation list

Usage:
  cert-ripper validate [flags]

Flags:
  -h, --help         help for validate
  -u, --url string   [Required] URL or hostname for which we would want to grab the certificate chain.
```

Example of usage:

```bash
.\cert-ripper.exe validate -u google.com
Certificate for host google.com is valid
```