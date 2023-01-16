1. Create a new role:

```sh
ghas-cli roles add -n Developer -d "Write + Access to Security tab" -b write -p security -o Malwarebytes -t ghp_redacted
```

2. Assign a custom role to a specific team on a repository:

```sh
ghas-cli roles assign -n my_team -p Developer -r my_repo -o Malwarebytes -t ghp_redacted
```

3. Assign the `Developer` role to all teams on all repositories they already have `Write` access to:

```sh
ghas-cli mass set_developer_role -o Malwarebytes -t ghp_redacted last_run.csv output.csv
```