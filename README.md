# 🔐 Simulação de Ataques de Força Bruta com Kali Linux e Medusa

Projeto prático desenvolvido para o bootcamp **Santander Cibersegurança (DIO)** com o objetivo de simular ataques de força bruta e *password spraying* em ambiente controlado, documentar evidências técnicas e propor medidas de mitigação.

> ⚠️ **Aviso Legal:** Todos os testes descritos neste repositório foram realizados exclusivamente em ambiente local isolado (`Host-Only`), utilizando máquinas virtuais vulneráveis criadas para fins educacionais. Nunca execute estas técnicas em sistemas sem autorização explícita.

---

## 🎯 Objetivos do Laboratório
- Configurar um ambiente de testes isolado entre atacante (**Kali Linux**) e alvo (**Metasploitable 2**).
- Executar ataques automatizados de autenticação com **Medusa** nos serviços **FTP**, **Web (DVWA)** e **SMB**.
- Analisar o comportamento dos serviços diante de múltiplas tentativas de login.
- Propor contramedidas práticas de defesa e endurecimento (*hardening*).

---

## 🏗️ Arquitetura do Ambiente

| Componente | Função | Configuração de Rede |
| :--- | :--- | :--- |
| **VirtualBox** | Hypervisor para virtualização das máquinas | Rede interna isolada (`Host-Only Adapter`) |
| **Kali Linux** | Máquina atacante (enumeração e testes com Nmap e Medusa) | IP: `192.168.56.102` |
| **Metasploitable 2** | Máquina alvo vulnerável (FTP, DVWA e SMB) | IP: `192.168.56.102` |

### Validação de Conectividade e Serviços
Antes dos ataques, foi realizado um mapeamento de portas no alvo para confirmar os serviços ativos:

```bash
nmap -sV -p 21,80,139,445 192.168.56.102
