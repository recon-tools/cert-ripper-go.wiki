`cert-ripper` can generate and decode Certificate Signing Requests.

# `request` subcommand

For handling CSRs, we can use the `request` subcommand, which also has 2 subcommands:

```bash
cert-ripper request -h
Create and decode CSRs (Certificate Signing Request)

Usage:
  cert-ripper request [command]

Available Commands:
  create      Create a CSR (certificate signing request)
  decode      Decode and print CSR file to the STDOUT in OpenSSL text format

Flags:
  -h, --help   help for request
```

## `create`

We can use the `create` subcommand to generate a CSR. It accepts the following arguments:

```bash
cert-ripper request create -h
Create a CSR (certificate signing request)

Usage:
  cert-ripper request create [flags]

Flags:
      --city strings                                [Optional] Locality/City (example: New-York). It can accept multiple values divided by comma. Default: none
  -c, --commonName string                           [Required] Hostname/Common name (example: domain.com).
      --country strings                             [Optional] Country code (example: US). It can accept multiple values divided by comma. Default: none
      --email strings                               [Optional] Email Addresses. It can accept multiple values divided by comma. Default: none
  -h, --help                                        help for create
      --oidEmail string                             [Optional] Object Identifier (OID) Email Address. Default: none
      --organization strings                        [Optional] Organization (example: Acme). It can accept multiple values divided by comma. Default: none
      --organizationUnit strings                    [Optional] Organization unit (example: IT). It can accept multiple values divided by comma. Default: none
      --postalCode strings                          [Optional] Postal Code. It can accept multiple values divided by comma. Default: none
      --signatureAlg signatureAlg[=SHA256WithRSA]   [Optional] Signature Algorithm (allowed values: SHA256WithRSA (default if omitted), SHA384WithRSA, SHA512WithRSA, SHA256WithECDSA, SHA384WithECDSA, SHA512WithECDSA) (default SHA256WithRSA)
      --state strings                               [Optional] Province/State (example: California). It can accept multiple values divided by comma. Default: none
      --street strings                              [Optional] Street Address. It can accept multiple values divided by comma. Default: none
      --subjectAlternativeHosts strings             [Optional] Subject Alternative Hosts. It can accept multiple values divided by comma. Default: none
  -t, --targetPath string                           [Optional] Target path for the CSR to be saved. Default: the certificate signature request will be saved in the current working directory with the name of csr.pem (default "csr.pem")
```

Examples of usage:

- Minimally required arguments:

```bash
cert-ripper request create --commonName ervinszilagyi.dev
```

- All arguments:

```bash
cert-ripper request create \
--commonName=ervinszilagyi.dev \
--country=RO \
--email=mail@ervinszilagyi.dev \
--oidEmail=mail@oid.com \
--organization="home,ACME" \
--organizationUnit="IT,HR" \
--postalCode=222111 \
--state=Mures \
--city="Tg Mures" \
--street="Gh. Doja" \
--subjectAlternativeHosts="alter.nativ,example.com" \
--targetPath=test.csr
```

The output of the `create` command will be a certificate signature request encoded in PEM format and a generated private key also encoded as PEM.

## `decode` subcommand

With the `decode` subcommand we can decode and display the content of a CSR (PEM file). The output will be displayed using OpenSSL text format.

Arguments for the `decode` command:

```bash
cert-ripper request decode -h                            
Decode and print CSR file to the STDOUT in OpenSSL text format

Usage:
  cert-ripper request decode [flags]

Flags:
  -h, --help                help for decode
  -s, --sourcePath string   [Required] Path for of the CSR file.
```

Example of usage:

```bash
cert-ripper request decode --sourcePath=csr.pem
```

Expected output:

<details>
  <summary>Expand Output</summary>

  ```
  Certificate Request:
    Data:
        Version: 0 (0x0)
        Subject: CN=ervinszilagyi.dev,SERIALNUMBER=22167656367313173805572090143216385654
        Subject Public Key Info:
            Public Key Algorithm: RSA
                Public-Key: (2048 bit)
                Modulus:
                    ed:a8:9c:d4:5d:05:7e:45:c9:dc:29:1b:27:54:a9:
                    70:a2:35:7a:4c:2d:69:14:c2:7d:73:5d:41:25:db:
                    c9:5e:f1:c3:39:a0:cc:e5:28:da:b6:43:26:00:11:
                    b9:4b:8a:f3:8a:5b:84:ce:b4:c6:db:7b:a1:9e:24:
                    b7:b4:20:bc:33:31:c6:a6:78:02:6f:7a:44:ee:dc:
                    82:e6:9a:1f:da:e9:55:b3:27:79:c2:9f:9b:84:0c:
                    ec:93:72:bc:72:76:bb:6b:41:80:10:d2:06:bd:2a:
                    5d:e7:1b:b8:e9:bb:b0:26:45:92:a8:9c:a2:b6:5c:
                    73:34:5a:a9:cb:29:d5:65:4d:4f:e7:d1:a3:44:ca:
                    b2:1c:b8:ba:51:82:54:78:49:c1:cf:2a:6b:63:78:
                    eb:d7:e3:93:69:06:be:e5:20:c5:0e:95:2a:b8:43:
                    c3:1b:4d:78:1f:92:a1:a9:c3:70:e1:53:64:35:4c:
                    16:b9:5b:02:b9:d3:75:bd:11:5b:84:96:dd:e6:ef:
                    ec:f3:17:16:4c:a3:aa:b0:34:8c:91:53:38:59:99:
                    8d:73:28:ba:0d:fa:ec:66:48:ba:b1:ff:22:c1:26:
                    9e:f0:53:d6:f3:bb:28:aa:0f:8e:59:4a:a6:18:c5:
                    eb:d7:e5:ca:9b:53:dc:16:d5:75:21:a8:58:cb:6b:
                    9f
                Exponent: 65537 (0x10001)
    Signature Algorithm: SHA256-RSA
         a2:af:36:3d:7e:af:d4:d4:c5:cf:75:05:4b:56:82:91:be:a0:
         e0:8d:ec:ac:f8:26:7b:dd:16:19:e7:89:06:d2:9f:cb:e7:2f:
         79:81:87:c4:7a:37:04:03:16:09:0f:2b:3e:3d:b5:7c:10:5f:
         a1:1d:24:7a:7b:d9:06:a9:8c:c9:f9:ac:68:22:5d:64:12:86:
         d8:ce:42:01:21:dd:e1:7a:58:e8:2c:7b:c5:9e:3a:9f:95:17:
         5d:ea:1e:b5:66:ca:b9:09:4a:e7:92:30:a2:e4:e9:04:07:05:
         f9:ca:6a:ec:23:72:b5:b3:7a:bf:6f:3a:0b:d4:97:25:1a:ca:
         97:2a:29:bd:cc:69:4e:6f:34:07:40:1c:ae:82:d9:fa:4f:e3:
         3a:82:dc:09:46:fe:63:e6:3b:0f:37:9c:4d:78:77:a5:10:fc:
         9a:40:d0:d9:2b:ae:72:da:86:06:4b:fd:8b:13:f7:9c:86:75:
         4b:e3:55:1d:04:33:6e:ac:d2:47:78:a9:9d:ed:a6:55:48:91:
         c2:52:56:39:99:bc:36:4a:4a:6f:ae:0f:1a:51:ae:5c:51:e2:
         38:7a:34:d9:cd:70:6f:f0:b5:6b:e2:40:a5:2e:ff:4b:4a:4f:
         81:98:5e:6a:dc:88:ae:05:c6:82:22:d3:19:b7:3c:4c:7b:d2:
         ec:3d:e3:bb
  ```
  
</details>