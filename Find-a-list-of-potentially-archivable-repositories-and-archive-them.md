This page explains how to find repositories that haven't been updated for a while in your organization, and archive them. It also provides a way to inform the repository owners what to do if they want to keep a repository read-write.

1. Generate a list of your organization's repositories:

```sh
ghas-cli repositories list -a False -d False -f list -o Malwarebytes -t ghp_redacted my_org_repos.txt
```

2. Filter repositories whose default branch has been updated since a specified date:

```sh
ghas-cli repositories archivable -t ghp_redacted -o Malwarebytes -u 2022-01-12 -f list my_org_repos.txt archivable_repositories.csv
```

Double check if needed, and keep the repositories that need to be archived in a text file, one repository name per line.

3. Create an issue to inform repository contributors the repository will be archived on a specified date:

```sh
ghas-cli mass issue_upcoming_archive -t ghp_redacted -o Malwarebytes -u 2023-01-31 archivable_repositories.txt
```

4. Archive the repositories:

```sh
ghas-cli mass archive -t ghp_redacted -o Malwarebytes archivable_repositories.txt
```

5. If needed, unarchive the repositories:

```sh
ghas-cli mass unarchive -t ghp_redacted -o Malwarebytes repos_to_unarchive.txt
```