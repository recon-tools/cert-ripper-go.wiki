`cert-ripper` supports converting certificates from PEM, CER, CRT, DER, P7B, P7C formats to PEM, CER, CRT, DER, P7B, P7C or OpenSSL TXT.

We can convert a certificate using the `convert` command:

```bash
cert-ripper convert -h
Convert a certificate from one format to another. Supported formats for the input certificate are: PEM,
CER, CRT, DER, P7B, P7C. In case of a PKCS7 (P7B, P7C) if the bundle contains multiple certificates, each certificate
will be saved converted and independently in the specified output format.

Usage:
  cert-ripper convert [flags]

Flags:
  -f, --format certFormat   [Optional] Exported certificate format; can be 'pem', 'crt', 'cer', 'der', 'p7b', 'p7c' or 'txt'. If omitted, the format will be attempted to be deduced from the targetPath. (default <unknown>)
  -h, --help                help for convert
  -s, --sourcePath string   [Required] Path to the input certificate file.
  -t, --targetPath string   [Required] Target path where the output certificate will be saved.
```

Example of usage:

```bash
cert-ripper convert -s certs/pkcs.p7b -t certs/crt.pem
```

We can override the output format with the `-f` or `--format` flag:

```bash
cert-ripper convert -s certs/pkcs.p7b -t certs/crt.random -f pem
```
