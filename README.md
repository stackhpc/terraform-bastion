bastion-terraform
=================

This repo contains Terraform script for provisioning a bastion host and
managing users and their SSH keys on the instance.

Configuration
-------------

On the repository, ensure the following variables are set:

    TF_API_TOKEN # obtained from <https://app.terraform.io/app/settings/tokens>
    TF_WORKSPACE # which matches the prefix bastion-

On the remote terraform backend, ensure that the following variables are defined:

    OS_APPLICATION_CREDENTIAL_SECRET
    OS_APPLICATION_CREDENTIAL_ID
    OS_AUTH_URL

Administration
--------------

To add a new user, create a new file under `authorized_keys/<user>` with the
SSH public key for the given user then create a pull request.

To remove a user, delete `authorized_keys/<user>` and create a pull request.

If you are running this on your local machine:

    terraform login # first time only
    terraform init  # first time only
    terraform apply

Access to bastion.stackhpc.com
------------------------------

The [Ansible playbook](stackhpc-bastion/access.yml) applies the same
`authorized_keys/<user>` files to the existing `bastion.stackhpc.com` host.
This host has its own deployment command. The Terraform workspaces for VGLab
and Sausage continue to manage their OpenStack instances.

Run the playbook with `ansible-core` from the repository root. Use an existing
SSH login with sudo on this host as `bastion_admin_user`. Include that login in
`bastion_shell_users`, along with any repository users who should be allowed
shell access. Replace `existing-admin` with the administrator's login and edit
the list before running:

```sh
ansible-playbook -i 'bastion.stackhpc.com,' stackhpc-bastion/access.yml \
  -e '{"bastion_admin_user":"existing-admin","bastion_shell_users":["existing-admin"]}'
```

The deployment login retains its existing SSH key configuration. For other
users, the repository files supply the authorized keys. Re-run the playbook
after changing keys or the shell allowlist. Removing a key file revokes that
user's repository-managed access without deleting their local account or home.

On new SSH connections, users outside the shell allowlist can use `ssh -J`
to reach a destination through the bastion. A direct login, remote command,
or SFTP session is refused. Verify both access paths after deployment:

```sh
ssh shell-user@bastion.stackhpc.com true
ssh jump-user@bastion.stackhpc.com true  # Expected to fail after authentication
ssh -J jump-user@bastion.stackhpc.com user@destination true
```

Maintainers
----------
See [CODEOWNERS](./.github/CODEOWNERS).
