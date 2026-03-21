# 🛡️ Zero-Trust Security & Database Automation
[![Author](https://img.shields.io/badge/Author-Melvin%20Okwara-blue?style=for-the-badge&logo=github)](https://github.com/MelvinOkwara)
[![HashiCorp Vault](https://img.shields.io/badge/Vault-1.15+-ff3e00?style=for-the-badge&logo=hashicorp&logoColor=white)](https://www.vaultproject.io/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-14+-336791?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Nginx](https://img.shields.io/badge/Nginx-Latest-009639?style=for-the-badge&logo=nginx&logoColor=white)](https://www.nginx.com/)

> **Architected by Melvin Okwara.**  
> A high-impact SRE project demonstrating the transition from static, vulnerable credentials to a dynamic, identity-based "Zero-Trust" infrastructure.

---

## 📖 Project Vision
In modern cloud environments, **static passwords are a liability.** This project eliminates "credential sprawl" and manual maintenance toil by automating the security lifecycle of both Database access and Web traffic encryption.

### Core Solutions Implemented:
*   **Dynamic Secret Generation:** Automated **PostgreSQL** to generate ephemeral users via **HashiCorp Vault**.
*   **Identity-Driven Access:** Implemented **AppRole Authentication** for machine-to-machine identity verification.
*   **Automated SSL/TLS Lifecycle:** Deployed **Certbot** with automated background timers to handle **Nginx** certificate renewals, ensuring 100% uptime.

---

## 🛠️ Technical Implementation Journey

<details>
<summary><b>Phase 1: Infrastructure & Vault Bootstrap</b></summary>

I began by hardening the Ubuntu environment and establishing the verified HashiCorp repository.
![Installation](screenshots/01_apt_setup.png)
![Security Key](screenshots/02_gpg_key.png)
![Repo Setup](screenshots/03_hashicorp_repo.png)
![Vault Install](screenshots/04_vault_install.png)

The server was initialized in a secure Dev state to capture master security parameters.
![Dev Server](screenshots/05_vault_dev_server.png)
</details>

<details>
<summary><b>Phase 2: Database Secrets Engine & Postgres Integration</b></summary>

I established a secure handshake between Vault and PostgreSQL, allowing the secrets engine to manage the DB's user table.
![Login](screenshots/06_vault_login.png)
![Enable DB](screenshots/07_enable_database_engine.png)

Postgres was configured with a dedicated Vault Admin role for user lifecycle management.
![Postgres Setup](screenshots/08_postgres_admin_setup.png)
![Password Alter](screenshots/09_alter_admin_password.png)
![Vault Config](screenshots/10_vault_db_config.png)
![Role Blueprint](screenshots/11_db_role_blueprint.png)
</details>

<details>
<summary><b>Phase 3: Automated SSL Renewal (Certbot)</b></summary>

Moved from manual certificate management to an automated pipeline.
![Certbot Update](screenshots/12_certbot_apt_update.png)
![Certbot Install](screenshots/13_certbot_install_init.png)
![Complete Install](screenshots/14_certbot_install_complete.png)

Verified the background renewal robot that eliminates the "Expired Certificate" risk.
![Timer Status](screenshots/15_certbot_timer_status.png)
![Dry Run](screenshots/16_certbot_dry_run.png)
</details>

<details>
<summary><b>Phase 4: Scaling to Machine Identity (AppRole)</b></summary>

Implemented the "Least Privilege" principle by creating restricted access policies for application clients.
![AppRole Enable](screenshots/17_enable_approle.png)
![Nano Policy](screenshots/18_nano_policy_config.png)
![Verify Status](screenshots/19_verify_approle_status.png)
![Policy Write](screenshots/20_vault_policy_write.png)
![AppRole Config](screenshots/21_configure_approle.png)

Generated unique RoleIDs and SecretIDs for secure machine authentication.
![RoleID](screenshots/22_get_role_id.png)
![SecretID](screenshots/23_get_secret_id.png)
![Test Login](screenshots/24_approle_test_login.png)
</details>

---

## 🏆 The "Final State" Victory
By resolving environment token conflicts and unsetting legacy session variables, I successfully reached the project goal: **On-demand, dynamic credential generation.**

![Final Success](screenshots/27_final_dynamic_secret.png)

**SRE Impact:**
*   **Zero Manual Toil:** Certificates renew automatically.
*   **Zero Static Passwords:** DB credentials exist only while the application needs them.
*   **Audit Ready:** Every credential generated is logged and tracked by Vault.

---

## 👤 Author: Melvin Okwara
**Database Site Reliability Engineer & Automation Specialist**

*   **GitHub:** [@MelvinOkwara](https://github.com/MelvinOkwara)
*   **LinkedIn:** [Melvin Okwara](https://www.linkedin.com/in/melvin-okwara-3a8b81330/)
*   **Project Repository:** [Zero-Trust Vault Automation](https://github.com/MelvinOkwara/zero-trust-vault-automation)

---
*Developed as part of a high-level Infrastructure Security & SRE lab.*
