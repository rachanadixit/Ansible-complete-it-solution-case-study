# Case Study: Ansible for a Complete IT Solution

## 1. Introduction
Ansible is an open-source automation platform used for:
- Provisioning infrastructure
- Configuration management
- Application deployment
- Orchestration across multiple systems
- Security automation and compliance
- Continuous delivery support

Ansible is **agentless**, which means no software agent is required on managed nodes. It connects using SSH (Linux) or WinRM (Windows), making adoption simple and fast.

This case study demonstrates how Ansible can be used as a complete IT automation solution for a mid-sized organization.

## 2. Problem Statement
A company named **ABC Retail Tech** has the following challenges:
- Manual server setup takes too much time.
- Application deployments are inconsistent between test and production.
- Configuration drift causes outages.
- Security patches are not applied regularly.
- Teams use different tools, creating operational silos.

The organization needs one unified automation platform.

## 3. Why Ansible
Ansible was selected because:
1. It is easy to learn (YAML-based playbooks).
2. It is agentless and lightweight.
3. It supports cloud, virtual, and physical infrastructure.
4. It scales from small labs to enterprise environments.
5. It integrates with CI/CD tools and security workflows.

## 4. Case Study Scope
This assignment covers six major Ansible applications:
1. Provisioning
2. Configuration Management
3. Application Deployment
4. Continuous Delivery
5. Security Automation
6. Orchestration

## 5. Architecture Overview
- **Control Node**: System where Ansible is installed.
- **Managed Nodes**: Target servers (web/app/db).
- **Inventory**: Defines hosts and groups.
- **Playbooks**: YAML files that describe desired state.
- **Roles**: Reusable structure for tasks, templates, handlers.

For this demo, we use localhost to simulate managed infrastructure safely.

## 6. Demonstration (Hands-on)

### 6.1 Prerequisites
Install:
- Python 3
- Ansible

Verify:
```powershell
python --version
ansible --version
```

### 6.2 Project Files in this Assignment
- `inventory.ini` -> inventory definition
- `site.yml` -> main orchestration playbook
- `group_vars/all.yml` -> reusable variables
- `templates/index.html.j2` -> deployed app page template

### 6.3 Inventory
This demo uses local execution:
```ini
[web]
localhost ansible_connection=local
```

### 6.4 Run the Playbook
```powershell
ansible-playbook -i inventory.ini site.yml
```

Expected outcomes:
- Required packages are installed.
- Nginx is configured and started.
- Sample application page is deployed.
- Security hardening tasks are applied.
- Final validation checks run.

### 6.5 Validate Deployment
```powershell
ansible -i inventory.ini web -m shell -a "systemctl status nginx --no-pager"
ansible -i inventory.ini web -m shell -a "curl -I http://localhost"
```

## 7. Application-Wise Explanation

### 7.1 Provisioning
Provisioning means preparing servers and base software automatically.

In this case study:
- Ansible installs required packages (`nginx`, `curl`).
- It ensures target infrastructure is ready for application hosting.

Benefits:
- Fast environment setup
- Consistent base image/state
- Less manual error

### 7.2 Configuration Management
Configuration management keeps systems in the desired state continuously.

In this case study:
- Nginx config and service state are declared in playbook.
- If drift occurs, re-running playbook restores correct state.

Benefits:
- Idempotent operations (safe to run repeatedly)
- No configuration drift
- Better reliability

### 7.3 Application Deployment
Application deployment publishes app files and services automatically.

In this case study:
- A templated HTML file is deployed to `/var/www/html/index.html`.
- Deployment is version-aware using variables.

Benefits:
- Repeatable deployments
- Easy rollback/version update
- Standardized release process

### 7.4 Continuous Delivery
Ansible supports CD by making deployment scripts version-controlled and reusable in pipelines.

In this case study:
- `ansible-playbook` command can be triggered by Jenkins/GitHub Actions after code merge.
- Same automation is reused across test/stage/prod with different inventories.

Benefits:
- Faster release cycles
- Reduced manual intervention
- Consistent quality gates

### 7.5 Security Automation
Security tasks should be automated, not done as one-time checks.

In this case study:
- Permissions on web content are set securely.
- Package cache update and managed patching are automated.
- Optional hardening checks can be integrated into the same playbook.

Benefits:
- Better compliance
- Faster remediation
- Security-by-default operations

### 7.6 Orchestration
Orchestration coordinates multiple tasks in the correct order.

In this case study:
- Provisioning runs before deployment.
- Service restart happens only when needed.
- Health checks execute at the end.

Benefits:
- Correct dependency flow
- Lower failure rates
- End-to-end automation

## 8. Output Evidence: Where Screenshots Are Required
Add screenshots in your assignment report at these exact points:

1. **Tool Installation Proof**
   - Command: `ansible --version`
   - Why: proves Ansible is installed.

2. **Inventory File**
   - Screenshot of `inventory.ini` in editor.
   - Why: shows target host definitions.

3. **Main Playbook**
   - Screenshot of `site.yml` in editor.
   - Why: demonstrates automation logic.

4. **Playbook Execution Start**
   - Command shown: `ansible-playbook -i inventory.ini site.yml`
   - Why: evidence of real execution.

5. **Play Recap**
   - Screenshot of final `PLAY RECAP` section.
   - Why: confirms completed tasks and changed/ok counts.

6. **Service Status Validation**
   - Command output: `systemctl status nginx`.
   - Why: proves service is running.

7. **Application Page Check**
   - Browser screenshot of `http://localhost`.
   - Why: proves deployed app is accessible.

8. **Optional CI/CD Trigger (if available)**
   - Screenshot of pipeline job calling Ansible.
   - Why: supports continuous delivery claim.

## 9. Suggested Screenshot Naming Convention
Use names like:
- `01-ansible-version.png`
- `02-inventory-file.png`
- `03-site-playbook.png`
- `04-playbook-run-start.png`
- `05-play-recap.png`
- `06-nginx-status.png`
- `07-browser-output.png`
- `08-cicd-run.png`

## 10. Challenges and Mitigation
- **Challenge**: Different package managers across OS.
  - **Mitigation**: Use variables/conditionals for distro-specific tasks.
- **Challenge**: Credential management.
  - **Mitigation**: Use Ansible Vault for secrets.
- **Challenge**: Team onboarding.
  - **Mitigation**: Role-based playbook structure and documentation.

## 11. Result and Impact
After implementing Ansible:
- Provisioning time reduced significantly.
- Deployments became repeatable and stable.
- Security controls became part of regular automation.
- Operations and development teams collaborated through common playbooks.

## 12. Conclusion
Ansible provides a single, practical automation platform that combines provisioning, configuration management, deployment, security automation, continuous delivery enablement, and orchestration. This makes it a strong choice for complete IT solutions in both academic labs and enterprise environments.

## 13. Viva / Examiner Quick Questions (Optional)
1. Why is Ansible called agentless?
2. What is idempotency in Ansible?
3. Difference between playbook and role?
4. How does Ansible integrate with CI/CD?
5. What is Ansible Vault used for?

---

## Appendix A: Commands Used
```powershell
ansible --version
ansible-playbook -i inventory.ini site.yml
ansible -i inventory.ini web -m shell -a "systemctl status nginx --no-pager"
ansible -i inventory.ini web -m shell -a "curl -I http://localhost"
```

## Appendix B: Notes for Submission
- Attach this README as your written explanation.
- Insert the required screenshots in the same sequence listed in Section 8.
- If your system uses Apache instead of Nginx, mention it and provide equivalent command outputs.
