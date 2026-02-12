Automated Multi-Tier Web Architecture with Ansible & AWX

📌 Project Overview

This project demonstrates the automated deployment of a multi-tier web environment using Ansible and AWX.
The architecture follows a layered approach separating reverse proxy, application server and database components. Infrastructure provisioning is performed using Vagrant, while configuration management and service orchestration are handled through Ansible roles and AWX.
The goal of this project is to showcase infrastructure automation, modular role design and environment-based configuration following DevOps best practices.

🏗 Architecture

The environment consists of four virtual machines:
- Control Node – Ansible & AWX orchestration
- Reverse Proxy Server – Apache configured as reverse proxy
- Web Server – Apache + PHP + PrestaShop
- Database Server – MySQL/MariaDB

Traffic Flow

Client → Reverse Proxy → Web Server → Database

🧰 Technologies Used

- Ansible
- AWX
- Vagrant
- Apache HTTP Server
- MySQL / MariaDB
- Linux (Debian/Ubuntu-based systems)

📂 Project Structure

The project follows a modular Ansible role-based structure to ensure scalability and maintainability.

⚙️ Deployment Process

🔎 DevOps Concepts Demonstrated

- Infrastructure automation
- Idempotent configuration management
- Modular Ansible roles
- Reverse proxy architecture
- Service dependency handling
- Environment-based inventory separation
- Centralized orchestration via AWX

🛡 Security Considerations

- Non-root remote execution
- Role-based configuration
- Service isolation across nodes
- Controlled database access
- Reverse proxy traffic handling

📈 Possible Improvements

- Future iterations of this project could include:
- Containerization with Docker
- Cloud deployment (AWS/Azure)
- Infrastructure as Code using Terraform
- CI/CD pipeline integration
- Monitoring integration (Prometheus + Grafana)
- High availability configuration

📚 Lessons Learned

- Importance of modular role design in Ansible
- Managing inter-service dependencies
- Ensuring idempotency in automation tasks
- Reverse proxy configuration challenges
- Structuring automation for scalability

🎯 Purpose of the Project

This repository was built as a hands-on automation exercise to strengthen DevOps fundamentals and configuration management practices.
