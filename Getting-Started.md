# MacOS 

## Install `cert-ripper` with Homebrew/Linuxbrew

Run the following commands:

```bash
brew tap recon-tools/homebrew-recon-tools
brew install cert-ripper-go
```

## Install with `go get`:

```bash
go install -v github.com/recon-tools/cert-ripper-go@latest
```

Alternatively, we can manually download the executables from the [release](https://github.com/recon-tools/cert-ripper-go/releases) page.

# Debian/Ubuntu

ppa coming, for now download the executable from the [release](https://github.com/recon-tools/cert-ripper-go/releases) page.

# Windows/Other

Download the executable from the releases page: https://github.com/recon-tools/cert-ripper-go/releases.

# Basic Usage

We can access the help with the `-h` flag:

```bash
cert-ripper -h
The simplified x509 certificate tool.

Usage:
  cert-ripper [command]

Available Commands:
  completion  Generate the autocompletion script for the specified shell
  convert     Convert a certificate from one format to another
  export      Fetch the certificate chain from a remote location and save them in a local directory
  generate    Generate a self-signed certificate
  help        Help about any command
  print       Fetch the certificate chain from a remote location and print them to the standard output
  request     Create and decode CSRs (Certificate Signing Request)
  validate    Validate the certificate

Flags:
  -h, --help      help for cert-ripper
  -v, --version   version for cert-ripper
```

Examples of using `cert-ripper`:

- Fetch certificate chain:

```bash
cert-ripper print --url=ervinszilagyi.dev
```

- Generate a CSR:

```bash
cert-ripper request create --commonName ervinszilagyi.dev
```

- Decode a CSR:

```bash
cert-ripper request decode --path=csr.pem
```

- Generate a self-signed certificate:

```bash
cert-ripper generate fromstdio --commonName=ervinszilagyi.dev --validFrom="2023-05-09 15:04:05" --validFor=3600 --isCa
```

- Convert a certificate from .p7b format to .pem:

```bash
cert-ripper convert -s certs/pkcs.p7b -t certs/crt.pem
```