# Ansible Role: Puppet

Ansible Galaxy role for installing and configuring the open-source Puppet Server and Puppet Agent on supported Debian- and Red Hat-based systems.

The role supports Ubuntu, Rocky Linux, and AlmaLinux.

## Requirements

- Ansible >= 2.14
- Supported operating systems:
  - Ubuntu 20.04 (Focal)
  - Ubuntu 22.04 (Jammy)
  - Rocky Linux 8 and 9
  - AlmaLinux 8 and 9
- Access to the official Puppet package repositories

## Supported platforms

| Operating system | Version | Package manager | Status |
|---|---:|---|---|
| Ubuntu | 20.04 | APT | Supported |
| Ubuntu | 22.04 | APT | Supported |
| Rocky Linux | 8 | DNF | Supported |
| Rocky Linux | 9 | DNF | Supported |
| AlmaLinux | 8 | DNF | Supported |
| AlmaLinux | 9 | DNF | Supported |

Ubuntu 24.04 is not currently supported by this role.

## Puppet version

Puppet 7 is used by default. Puppet 8 can be selected using the `puppet_version` variable.

```yaml
puppet_version: "7"
```

To use Puppet 8:

```yaml
puppet_version: "8"
```

The role selects the appropriate Puppet repository package for the target operating system.

## Role variables

### Puppet version and packages

```yaml
puppet_version: "7"
puppetserver_package_name: "puppetserver"
puppetserver_service_name: "puppetserver"
```

### Puppet Server configuration

```yaml
puppetserver_certname: "puppet"
puppet_environment: "production"
puppetserver_port: 8140
```

The `puppetserver_certname` value must resolve to the Puppet Server from Puppet agents and must be present in the server certificate.

### Repository management

```yaml
puppet_manage_repository: true
```

When enabled, the role configures the official Puppet repository for the target operating system:

- APT repository on Ubuntu
- RPM repository on Rocky Linux and AlmaLinux

Repository configuration is handled automatically according to the operating system and its major version.

### JVM memory

By default, the role keeps the Puppet Server package defaults:

```yaml
puppetserver_java_min_heap: ""
puppetserver_java_max_heap: ""
```

To override the JVM heap:

```yaml
puppetserver_java_min_heap: "512m"
puppetserver_java_max_heap: "1024m"
```

Additional JVM arguments:

```yaml
puppetserver_java_extra_args:
  - "-Djruby.logger.class=com.puppetlabs.jruby_utils.jruby.Slf4jLogger"
```

The role configures the JVM environment using the platform-specific Puppet Server configuration file:

- Ubuntu: `/etc/default/puppetserver`
- Rocky Linux / AlmaLinux: `/etc/sysconfig/puppetserver`

Only the relevant JVM arguments are modified; other package-managed settings are preserved.

### Puppet command symlink

The role can create a convenient symlink:

```yaml
puppet_manage_command_symlink: true
puppet_command_symlink: "/usr/local/bin/puppet"
puppet_command_path: "/opt/puppetlabs/bin/puppet"
```

This allows running Puppet commands without specifying the full installation path:

```bash
sudo puppet agent -t
```

To disable the symlink:

```yaml
puppet_manage_command_symlink: false
```

## Example

```yaml
---
- name: Install Puppet Server
  hosts: puppet_servers
  become: true

  roles:
    - role: halif.puppet
      vars:
        puppet_version: "7"
        puppetserver_certname: "puppet"
        puppet_environment: "production"
        puppetserver_java_min_heap: "512m"
        puppetserver_java_max_heap: "1024m"
```

## What the role does

The role:

1. Validates the target operating system.
2. Configures the official Puppet package repository.
3. Imports the Puppet repository GPG key on RPM-based systems.
4. Installs Puppet Server and its required packages.
5. Installs Puppet Agent.
6. Configures `/etc/puppetlabs/puppet/puppet.conf`.
7. Configures Puppet Server JVM arguments.
8. Enables and starts the Puppet Server systemd service.
9. Optionally creates the Puppet command symlink.

## Puppet configuration

The generated `puppet.conf` contains:

```ini
[main]
certname = puppet
server = puppet
environment = production

[server]
certname = puppet
port = 8140
```

Values can be customized through role variables.

## Testing

Molecule is used for integration testing.

The CI pipeline runs linting and Molecule tests through GitHub Actions.

### CI checks

```text
Lint
  ├── yamllint
  └── ansible-lint

Molecule
  ├── syntax
  ├── create
  ├── converge
  ├── verify
  └── destroy
```

The test matrix covers the supported Ubuntu, Rocky Linux, and AlmaLinux releases.

## Local linting

Install the required tools:

```bash
python -m pip install --upgrade pip
pip install ansible-core ansible-lint yamllint
```

Run YAML linting:

```bash
yamllint -c .config/yamllint.yml .
```

Run Ansible linting:

```bash
ansible-lint -c .config/ansible-lint.yml .
```

Molecule integration tests are executed in GitHub Actions.

## License

MIT