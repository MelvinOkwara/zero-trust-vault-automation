# 🛡️ Zero-Trust Security & Database Automation
[![HashiCorp Vault](https://img.shields.io/badge/Vault-1.15+-ff3e00?style=for-the-badge&logo=hashicorp&logoColor=white)](https://www.vaultproject.io/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-14+-336791?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Nginx](https://img.shields.io/badge/Nginx-Latest-009639?style=for-the-badge&logo=nginx&logoColor=white)](https://www.nginx.com/)

> A professional SRE project demonstrating the shift from static credentials to dynamic, identity-based secrets management and automated SSL lifecycles.

## 📖 Project Overview
In this project, I architected a secure infrastructure pipeline to eliminate two of the most common manual "toils" in DevOps: **expired SSL certificates** and **leaked database passwords.**

### Key Solutions:
*   **Dynamic Secrets:** Implemented HashiCorp Vault to generate ephemeral PostgreSQL users that expire automatically after 1 hour.
*   **Identity-Based Access:** Configured AppRole authentication to allow machine-to-machine identity verification.
*   **Automated SSL:** Deployed Certbot to handle Nginx certificate renewals via automated background timers.

---

## 🛠️ Step-by-Step Implementation

<details>
<summary><b>Phase 1: Server Setup & Installation (Click to expand)</b></summary>

I began by configuring the Ubuntu environment and establishing the official HashiCorp repository.
![Installation](screenshots/01_apt_setup.png)
![Security Key](screenshots/02_gpg_key.png)
![Repo Setup](screenshots/03_hashicorp_repo.png)
![Vault Install](screenshots/04_vault_install.png)

The server was launched in `dev` mode to reveal the initial security parameters.
![Dev Server](screenshots/05_vault_dev_server.png)
</details>

<details>
<summary><b>Phase 2: Database Connectivity (Click to expand)</b></summary>

I enabled the Database Secrets Engine and established a "Handshake" with a local PostgreSQL instance.
![Login](screenshots/06_vault_login.png)
![Enable DB](screenshots/07_enable_database_engine.png)

Postgres was configured with a dedicated Vault Admin role to manage user lifecycles.
![Postgres Setup](screenshots/08_postgres_admin_setup.png)
![Password Alter](screenshots/09_alter_admin_password.png)
![Vault Config](screenshots/10_vault_db_config.png)
![Role Blueprint](screenshots/11_db_role_blueprint.png)
</details>

<details>
<summary><b>Phase 3: SSL Automation (Click to expand)</b></summary>

Installed Certbot to handle automated renewals, replacing manual certificate rotations.
![Certbot Update](screenshots/12_certbot_apt_update.png)
![Certbot Install](screenshots/13_certbot_install_init.png)
![Complete Install](screenshots/14_certbot_install_complete.png)

Verified the background timers that ensure Nginx remains secure indefinitely.
![Timer Status](screenshots/15_certbot_timer_status.png)
![Dry Run](screenshots/16_certbot_dry_run.png)
</details>

<details>
<summary><b>Phase 4: Zero-Trust Identity - AppRole (Click to expand)</b></summary>

To remove the need for Master Tokens, I implemented AppRole authentication for application-level access.
![AppRole Enable](screenshots/17_enable_approle.png)
![Nano Policy](screenshots/18_nano_policy_config.png)
![Verify Status](screenshots/19_verify_approle_status.png)
![Policy Write](screenshots/20_vault_policy_write.png)
![AppRole Config](screenshots/21_configure_approle.png)

Generated the secure "ID Cards" (RoleID/SecretID) for the application.
![RoleID](screenshots/22_get_role_id.png)
![SecretID](screenshots/23_get_secret_id.png)
![Test Login](screenshots/24_approle_test_login.png)
</details>

---

## 🏆 Final Result: Automated Dynamic Secret Generation
After unsetting expired session tokens and re-authenticating via Root, the system successfully generated a unique, one-hour database credential on demand.

![Final Victory](screenshots/27_final_dynamic_secret.png)

**Security Impact:** Static passwords no longer exist in our application config. Every database user is unique, tracked, and automatically deleted.

---

## 👨‍💻 Author
**[Your Name]**
*   [LinkedIn](YOUR_LINKEDIN_URL)
*   [Portfolio](YOUR_PORTFOLIO_URL)
