# AMQ Broker 7 on RHEL 9 - Ansible sample

This is a **sample deployment scaffold**, not a Red Hat-certified automation collection. It is designed around the three-host, six-instance topology described in the accompanying SOP.

## Target design

| Host | Broker instance | Role | HA group | Core port |
|---|---|---|---|---:|
| dmule-amq-server-0 | broker-a | primary | amq-pair-A | 61616 |
| dmule-amq-server-0 | broker-c-backup | backup | amq-pair-C | 61617 |
| dmule-amq-server-1 | broker-b | primary | amq-pair-B | 61616 |
| dmule-amq-server-1 | broker-a-backup | backup | amq-pair-A | 61617 |
| dmule-amq-server-2 | broker-c | primary | amq-pair-C | 61616 |
| dmule-amq-server-2 | broker-b-backup | backup | amq-pair-B | 61617 |

The primary and backup of each pair are on different physical hosts. Each instance has an independent data directory.

## Version and support baseline

The sample is written for the AMQ Broker 7.14 / Artemis 2.53.0 configuration family. Red Hat's component mapping page maps AMQ Broker 7.14 to upstream Artemis 2.53.0. The exact Red Hat archive build, Java version, architecture, and RHEL minor release must still be confirmed against your subscription/support portal before deployment.

Red Hat lists RHEL 9 x86_64 with OpenJDK 17, 21, and 25 as tested for AMQ Broker 7.14. This sample defaults to OpenJDK 17; change the variable if your platform standard specifies another tested runtime.

## Project layout

- `inventory/hosts.yml`: three hosts and management IPs.
- `host_vars/`: two broker instance definitions per host, including HA role, group, local connector and static seed endpoints.
- `group_vars/all.yml`: release, paths, ports, package and cluster options.
- `group_vars/all/vault.yml.example`: secret variable template. Copy to `vault.yml`, replace placeholders, and encrypt it with Ansible Vault.
- `roles/amq_broker/templates/`: Jinja2 templates for seed connectors, cluster/HA configuration, systemd units, and a reference management RBAC snippet.
- `roles/amq_broker/tasks/`: preflight, install, instance creation, configuration and systemd tasks.
- `playbooks/start-primary.yml`: starts only primary instances.
- `playbooks/start-backups.yml`: starts backups after primaries and checks for new synchronization/announcement markers appended after the start attempt; use the separate validation playbook for routine checks of already-running instances.
- `playbooks/validate-config.yml`: validates XML and displays relevant logs.

## Important pre-deployment work

1. Download the exact AMQ Broker archive from the Red Hat Customer Portal. Place it under `files/` and update `amq_archive_name`, the extracted directory name, and SHA-256 in `group_vars/all.yml`.
2. Confirm the archive extracts to the directory configured by `amq_home`.
3. Copy `group_vars/all/vault.yml.example` to `group_vars/all/vault.yml`, replace both passwords, then run `ansible-vault encrypt group_vars/all/vault.yml`.
4. Keep the Vault file encrypted and out of Git history. Do not place secrets in inventory, `--extra-vars`, shell history, or playbook output.
5. Review the prompts matched in `create_instances.yml` against the exact `artemis create` prompts for the downloaded build. `ansible.builtin.expect` requires `python3-pexpect` on the managed node.
6. Run this only against fresh broker instance paths. It skips instance creation when `etc/broker.xml` already exists and refuses to add HA blocks over pre-existing un-managed HA/cluster XML. Do not point it at production instances as an in-place migration.
7. Ensure DNS, routing, firewall, TLS, storage, SELinux and service account controls are complete before broker startup.

## Run from the Ansible control/bastion node

```bash
# Install ansible-core on the control node using your approved repository.
ansible --version

# Prepare secrets.
cp group_vars/all/vault.yml.example group_vars/all/vault.yml
$EDITOR group_vars/all/vault.yml
ansible-vault encrypt group_vars/all/vault.yml

# Put the verified vendor archive in files/ and edit its exact SHA-256.

# Validate inventory and syntax.
ansible-inventory --graph
ansible-playbook playbooks/site.yml --syntax-check
ansible-playbook playbooks/site.yml --list-hosts

# Review check-mode output. Expect may not simulate interactive creation correctly.
ansible-playbook playbooks/site.yml --check --diff --ask-vault-pass

# Apply to fresh broker hosts, one physical host at a time.
ansible-playbook playbooks/site.yml --ask-vault-pass

# Inspect each generated broker.xml and systemd unit before startup.
ansible-playbook playbooks/validate-config.yml --ask-vault-pass

# Start primary brokers first; then start backup instances.
ansible-playbook playbooks/start-primary.yml --ask-vault-pass
ansible-playbook playbooks/start-backups.yml --ask-vault-pass
```

Use `--vault-password-file` instead of `--ask-vault-pass` only when your organization has an approved protected vault-password mechanism.

## What the role does

- Checks that managed hosts are RHEL 9.
- Installs the configured OpenJDK and sample prerequisites (`libaio`, `unzip`, `python3-pexpect`, `libxml2`, etc.).
- Creates the `amq-broker` OS service account.
- Verifies the archive SHA-256 before extraction.
- Creates two broker instances per host, with login required and port offset 0/1.
- Backs up each generated `broker.xml`, updates the existing `netty-connector`, and inserts Jinja2-managed static seed connectors, credentials, cluster connection, and HA policy.
- Installs one systemd unit per broker instance. It does not start the services during `site.yml`.
- Starts primaries and backups through separate playbooks.

## Review the generated configuration

The role preserves the vendor-generated `broker.xml` and manages marked blocks using `blockinfile`. It expects one existing connector named `netty-connector`, and it intentionally refuses to add HA and cluster configuration to a fresh config that already contains un-managed custom HA/cluster sections.

The cluster username is configured as `amq-cluster-user`; the same cluster password is stored in Ansible Vault and rendered into each `broker.xml`. The cluster password is not printed in Ansible output (`no_log: true`). File mode is set to `0640`. For password-at-rest masking, use the broker's `artemis mask` utility and AMQ `ENC(...)` syntax, and verify the output against the release's documentation before enabling it.

## Operational limitations

- `AMQ221025` means data-file transfer is in progress; it is not the completion marker.
- `AMQ221024` indicates the backup reports synchronized with its primary; `AMQ221031` indicates the backup announced.
- A service process being active is not proof of HA synchronization.
- Static connectors are bootstrap seeds. Confirm all three primary brokers appear in cluster topology after convergence.
- `ON_DEMAND` cluster load balancing does not replicate every message to every primary. Replication is scoped to each primary/backup pair.
- This sample uses embedded broker coordination with `vote-on-replication-failure=true`. Review the AMQ 7.14 HA limitations. Red Hat recommends considering ZooKeeper coordination for stronger split-brain and journal-version coordination; ZooKeeper is a third-party component and not supported/maintained by Red Hat. Do not combine the ZooKeeper policy with the embedded `<primary>` / `<backup>` policy.
- The initial synchronization playbook captures each backup log size before the start attempt and checks for `AMQ221024` / `AMQ221031` appended afterward. This is intended for initial activation; if a backup is already running, use the validation playbook and current management/log checks rather than expecting a new startup marker. A historical marker alone does not prove a backup is healthy now.
- No automated failover test is performed. Test in a non-production environment and then during an approved maintenance window, one pair at a time.

## No automated changes to firewall or SELinux

The role intentionally does not open ports or disable SELinux. Coordinate firewall rules and use approved SELinux port labeling/policy if required. Typical listener ports depend on enabled protocols and generated acceptors. Verify actual acceptors in `broker.xml` and the web console bind in `bootstrap.xml`; do not assume every listener gets the same port offset. Restrict console/Jolokia/JMX access to the management network.

## Not included

- TLS certificate/keystore deployment.
- Dedicated separate admin and view-only user provisioning (the management RBAC reference snippet is included, but user creation must be completed using the broker CLI / approved identity store).
- Application queues/addresses and business security-settings.
- ZooKeeper deployment or configuration.
- Load balancer deployment and application-specific failover URI.
- Backup/restore of production journals.

Complete these as approved site-specific tasks before production.
