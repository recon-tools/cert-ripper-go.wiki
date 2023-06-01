# Motivation

`cert-ripper` is a command line tools that can be used to aid working with x509 certificates. The purpose of creating this tool was to simplify the process of dealing with x509 certificates, CSRs and certificate chains.
All of the functionality offered by `cert-ripper` can also be achieved by [openssl](https://wiki.openssl.org/index.php/Command_Line_Utilities) command. The aim for `cert-ripper` was to avoid the cryptic nature of all the arguments required by `openssl`.  

Currently it offers the following features:
- fetch certificate chain from a host
- save certificates in different formats (PEM, DER, P7B, OpenSSL text)
- generate and decode certificate signing requests (CSR)
- generate self-signed certificates
- convert certificate from a format to another

# Table of Contents

- [Getting Started](https://github.com/recon-tools/cert-ripper-go/wiki/Getting-Started)
- [Fetching Certificate Chains from Remote Hosts](https://github.com/recon-tools/cert-ripper-go/wiki/Fetching-Certificate-Chains-from-Remote-Hosts)
- [Working with CSRs (Certificate Signing Request)](https://github.com/recon-tools/cert-ripper-go/wiki/Working-with-CSRs-(Certificate-Signing-Request))
- [Working with Self-Signed Certificates](https://github.com/recon-tools/cert-ripper-go/wiki/Working-with-Self-Signed-Certificates)
- [Convert Certificate from a Format to Another](https://github.com/recon-tools/cert-ripper-go/wiki/Convert-Certificate-from-a-Format-to-Another)
- [Validate a Remote Certificate](https://github.com/recon-tools/cert-ripper-go/wiki/Validate-a-Remote-Certificate)

# Contribution

Every contribution/bugix is welcomed. If you want to contribute, please create a pull request.
GitHub guideline for contributions: https://docs.github.com/en/get-started/quickstart/contributing-to-projects