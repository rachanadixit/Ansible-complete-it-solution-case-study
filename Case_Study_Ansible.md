# BIT26VS01 - DevOps Laboratory (VSEC)
## Case Study: Ansible as a Complete IT Solution

Name: ____________________  
Roll No: __________________  
Class/Section: ____________  
Date: 15-04-2026  

---

## 1. Aim
To study and implement Ansible for end-to-end IT automation, including provisioning, configuration management, application deployment, continuous delivery support, security automation, and orchestration.

## 2. Objective
- Understand Ansible fundamentals and architecture.
- Demonstrate Ansible playbook execution for a practical scenario.
- Show how Ansible solves common infrastructure and deployment problems.
- Collect execution evidence using terminal and browser screenshots.

## 3. Introduction
Ansible is an open-source, agentless automation platform that simplifies infrastructure and application automation. It uses YAML-based playbooks to define desired system state and performs tasks over SSH/WinRM. Because it is agentless and human-readable, Ansible is widely adopted for fast, reliable, and repeatable IT operations.

Ansible can unify:
- Provisioning
- Configuration management
- Application deployment
- Continuous delivery workflows
- Security automation
- Multi-system orchestration

## 4. Problem Statement
In many organizations, operations teams face:
- Slow manual server setup
- Inconsistent configuration across environments
- Deployment failures due to human error
- Delayed patching and weak security hygiene
- Lack of coordination between infra, app, and release teams

A single automation approach is required to reduce complexity and improve reliability.

## 5. Proposed Solution Using Ansible
Ansible is used as the common automation layer where:
- Inventory defines managed hosts.
- Playbooks define desired system behavior.
- Variables and templates standardize deployment.
- Re-running playbooks corrects drift and ensures consistency.

## 6. System Architecture
- Control Node: Machine where Ansible is installed and run.
- Managed Node(s): Target machine(s) where tasks are applied.
- Inventory: Host/group definitions.
- Playbook: Ordered automation steps.
- Template: Dynamic app content generation.

For this lab submission, localhost is used as managed node for safe demonstration.

## 7. Files Used in This Assignment
- [README.md](README.md)
- [inventory.ini](inventory.ini)
- [site.yml](site.yml)
- [group_vars/all.yml](group_vars/all.yml)
- [templates/index.html.j2](templates/index.html.j2)

## 8. Procedure
1. Install and verify Ansible.
2. Create inventory with local target host.
3. Write a playbook to install packages and configure web server.
4. Deploy sample application page using template.
5. Start and enable web service.
6. Validate deployment through HTTP checks.
7. Record outputs and attach screenshots.

## 9. Commands Executed
```powershell
ansible --version
ansible-playbook -i inventory.ini site.yml
ansible -i inventory.ini web -m shell -a "systemctl status nginx --no-pager"
ansible -i inventory.ini web -m shell -a "curl -I http://localhost"
```

## 10. Output and Observation
After successful playbook execution:
- Required packages are installed.
- Web root is prepared.
- Application page is deployed from template.
- Nginx service is started and enabled.
- HTTP status confirms application accessibility.

The final PLAY RECAP shows successful task counts.

## 11. Application-Wise Explanation of Ansible

### 11.1 Provisioning
Provisioning automates system readiness by creating or preparing compute resources and essential packages.

In this assignment:
- Ansible installs required software stack for hosting.
- Environment setup becomes repeatable and fast.

Impact:
- Reduced setup time
- Less manual work
- Standard baseline across systems

### 11.2 Configuration Management
Configuration management ensures servers remain in desired state.

In this assignment:
- Service state and file permissions are managed declaratively.
- Re-execution corrects accidental changes (drift control).

Impact:
- Improved reliability
- Idempotent behavior
- Predictable infrastructure state

### 11.3 Application Deployment
Application deployment automates artifact publishing and service readiness.

In this assignment:
- A templated index page is deployed to web root.
- Deployment uses centralized variables for controlled changes.

Impact:
- Consistent rollout
- Easier updates/versioning
- Lower deployment errors

### 11.4 Continuous Delivery
Continuous delivery requires automation that can be integrated with build/release tools.

In this assignment:
- The same playbook command can be triggered from Jenkins/GitHub Actions.
- Environment-specific inventories can promote releases from test to production.

Impact:
- Faster release cadence
- Repeatable pipeline stages
- Better cross-team collaboration

### 11.5 Security Automation
Security automation embeds controls into normal operations.

In this assignment:
- File permissions and managed package updates are automated.
- Security checks can be appended to the same playbook flow.

Impact:
- Better compliance posture
- Reduced delayed remediation
- Security integrated into deployment lifecycle

### 11.6 Orchestration
Orchestration coordinates multiple automation steps in dependency order.

In this assignment:
- Package install occurs before deployment.
- Service activation follows configuration.
- Validation checks run at the end.

Impact:
- Correct execution order
- Lower risk of partial failures
- Complete workflow automation

## 12. Screenshots Required in Final Assignment
Attach screenshots at these points:

1. Ansible installation proof (ansible --version output)
2. Inventory file in editor ([inventory.ini](inventory.ini))
3. Main playbook in editor ([site.yml](site.yml))
4. Playbook execution start command in terminal
5. Final PLAY RECAP section in terminal
6. Service status output for nginx
7. Browser output for localhost application page
8. Optional CI/CD pipeline execution proof

## 13. Suggested Screenshot Captions
- Figure 1: Ansible Version Verification
- Figure 2: Inventory Configuration
- Figure 3: Main Playbook Definition
- Figure 4: Playbook Execution
- Figure 5: Play Recap Summary
- Figure 6: Nginx Service Validation
- Figure 7: Application Access in Browser
- Figure 8: CI/CD Trigger (Optional)

## 13A. Execution Screenshot Section (Paste Images Here)
Store your images in a folder named `screenshots` inside this project and use these placeholders.

### Figure 1: Ansible Version Verification
![Figure 1 - Ansible Version Verification](screenshots/01-ansible-version.png.png)

### Figure 2: Inventory Configuration
![Figure 2 - Inventory Configuration](screenshots/02-inventory-file.png.png)

### Figure 3: Main Playbook Definition
![Figure 3 - Main Playbook Definition](screenshots/03-site-playbook.png.png)

### Figure 4: Playbook Execution
![Figure 4 - Playbook Execution](screenshots/04-playbook-run-start.png.png)

### Figure 5: Play Recap Summary
![Figure 5 - Play Recap Summary](screenshots/05-play-recap.png.png)

### Figure 6: Nginx Service Validation
![Figure 6 - Nginx Service Validation](screenshots/06-nginx-status.png.png)

### Figure 7: Application Access in Browser
![Figure 7 - Application Access in Browser](screenshots/07-browser-output.png.png)

### Figure 8: CI/CD Trigger (Optional)
Not Applicable (CI/CD pipeline screenshot not provided).

Note:
- If you do not have CI/CD execution, keep Figure 8 as "Not Applicable".
- Ensure each screenshot clearly shows command and output text.

## 14. Result
Ansible successfully automated a complete IT workflow from environment setup to application validation. The case study confirms that Ansible is practical for unifying provisioning, configuration, deployment, security practices, and orchestration in a single platform.

## 15. Conclusion
This case study demonstrates that Ansible is a powerful and simple automation platform for modern IT operations. Its agentless architecture, declarative playbooks, and reusable structure make it suitable for academic labs and enterprise environments alike. By using Ansible, organizations can reduce manual effort, improve consistency, and deliver applications with higher reliability.

## 16. Viva Questions
1. What does agentless automation mean in Ansible?
2. Why is idempotency important in playbook execution?
3. What is the difference between inventory and playbook?
4. How can Ansible be integrated with CI/CD tools?
5. What is Ansible Vault and why is it used?

## 17. References
1. Ansible Official Documentation: https://docs.ansible.com/
2. Red Hat Ansible Automation Platform Resources

---

### Submission Checklist
- [ ] Attach this report file.
- [ ] Attach all required screenshots in sequence.
- [ ] Ensure command outputs are readable.
- [ ] Keep file names and screenshot captions consistent.
