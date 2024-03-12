Note: this is also useful if one need to export a list of all dependencies from an organization (for compliance reasons for instance):

1. Export the list of repositories: `python3 src/cli.py repositories list -a false -d false -f list -o Malwarebytes -t xxxx repos.txt`
2. Use the `dependabot` command:

```
ghas-cli dependabot get_dependencies -o org_name -t ghp_token -r repo_name
```

You can then choose the format between `sbom`, `txt` and `csv`:

## SBOM

## TXT

## CSV
