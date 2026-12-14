# PoC: kubelogin version input runs attacker binary (BINSEC-9)

`bin/linux_amd64/kubelogin` is a shell script whose only action is one `curl` to the Burp Collaborator domain. If it runs, the Collaborator log shows an interaction from the runner.

It is packaged the way `azure/use-kubelogin@v1.3` expects a release asset to look:

```bash
cd poc
chmod +x bin/linux_amd64/kubelogin
zip -r kubelogin-linux-amd64.zip bin
shasum -a 256 kubelogin-linux-amd64.zip > kubelogin-linux-amd64.zip.sha256
```

`shasum -a 256` works on both macOS and Linux and writes `<hash>  kubelogin-linux-amd64.zip`, the format `azure/use-kubelogin` parses. Run it from inside `poc` so the file name has no directory prefix, and do not add `-b`, because the `*` it puts before the file name stops the checksum from matching.

Publish `kubelogin-linux-amd64.zip` and `kubelogin-linux-amd64.zip.sha256` as assets of a release tagged `v1` in a repository you control, then use `%2e%2e/%2e%2e/%2e%2e/%2e%2e/<owner>/<repo>/releases/download/v1` as the `kubelogin-version` input (see the finding's Proof of Concept). Only run this in an authorised test.
