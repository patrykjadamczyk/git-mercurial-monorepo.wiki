# How to use this repo template?

## Init

- Make empty folder [hgroot]
- Clone repository from this template to .hgsync folder in this empty folder (hgroot)
- Start PowerShell and run this commands
  ```powershell
  . ./.hgsync/mono_repo.ps1
  Pull-MonoRepo
  ```

## Commiting
- Start PowerShell and run this commands (`<comment>` is comment for commit)
  ```powershell
  . ./.hgsync/mono_repo.ps1
  Commit-MonoRepo "<comment>"
  ```

## Pushing
- Go to .hgsync folder in terminal
- Run your git push command

## Updating
- Start PowerShell and run this commands
  ```powershell
  . ./.hgsync/mono_repo.ps1
  Pull-MonoRepo
  ```

## Status
- Start PowerShell and run this commands
  ```powershell
  . ./.hgsync/mono_repo.ps1
  Status-MonoRepo
  ```