\# Zabbix Monitoring Lab (Docker + Kali Linux)



A hands-on network/system monitoring lab built with \*\*Zabbix 7.0 LTS\*\* running on \*\*Docker Compose\*\*, monitoring a \*\*Kali Linux VM\*\* (VMware) with a custom CPU alert that was tested under real load.



\## What this project demonstrates



\- Deploying a full monitoring stack with Docker Compose (Zabbix Server, Web UI, PostgreSQL, Agent 2)

\- Installing and configuring a Zabbix Agent 2 on a separate Linux host

\- Linking monitoring templates (`Linux by Zabbix agent`) to a host

\- Creating a custom trigger and validating it with a real CPU stress test

\- Troubleshooting a VMware virtual network issue (see below)



\## Architecture



| Component | Where it runs | Notes |

|---|---|---|

| Zabbix Server 7.0 | Docker (Windows host) | Port 10051 |

| Zabbix Web (Nginx) | Docker | Port 8080 |

| PostgreSQL 16 | Docker | Zabbix database |

| Zabbix Agent 2 (local) | Docker | Monitors the Zabbix server itself |

| Kali Linux VM | VMware Workstation (NAT, `192.168.80.0/24`) | Monitored host with Agent 2 on port 10050 |



\## Setup



\### 1. Start the stack



```bash

docker compose up -d

docker compose ps

```



Then open `http://localhost:8080` and sign in with the default `Admin` account. \*\*Change the default password immediately.\*\*



> Note: the compose file uses a placeholder database password. Change it, or move it to an `.env` file, before using this anywhere real.



\### 2. Monitor the local Zabbix server



In \*\*Data collection → Hosts → Zabbix server\*\*, set the Agent interface to connect by \*\*DNS\*\* (`agent`, port `10050`) instead of `127.0.0.1`, since the agent runs in a separate container.



\### 3. Add the Kali host



On Kali:



```bash

sudo apt update

sudo apt install zabbix-agent2 -y

sudo sed -i 's/^Server=.\*/Server=0.0.0.0\\/0/' /etc/zabbix/zabbix\_agent2.conf

sudo sed -i 's/^ServerActive=/#ServerActive=/' /etc/zabbix/zabbix\_agent2.conf

sudo sed -i 's/^Hostname=.\*/Hostname=kali/' /etc/zabbix/zabbix\_agent2.conf

sudo systemctl enable --now zabbix-agent2

```



> `Server=0.0.0.0/0` allows any source and is acceptable only in an isolated lab. In a real environment, restrict it to the Zabbix server IP.



In Zabbix: \*\*Create host\*\* with name `kali`, template `Linux by Zabbix agent`, group `Linux servers`, and an Agent interface at the Kali IP on port `10050`.



\### 4. Custom trigger and test



Trigger \*\*High CPU on kali\*\* (severity High):



```

avg(/kali/system.cpu.util,2m)>70

```



Test by loading all CPU cores on Kali:



```bash

yes > /dev/null \& yes > /dev/null \& yes > /dev/null \& yes > /dev/null \&

```



After about two to three minutes the trigger fired and a \*\*PROBLEM\*\* appeared. Stopping the load (`pkill yes`) returned the trigger to \*\*OK\*\*.



\## Screenshots



\*\*Both hosts available (ZBX green)\*\*



!\[Hosts availability](images/1-hosts-availability.png)



\*\*CPU utilization during the stress test\*\*



!\[CPU graph](images/2-cpu-graph.png)



\*\*Problem raised by the trigger\*\*



!\[Problem alert](images/3-problem-alert.png)



\*\*Trigger configuration\*\*



!\[Trigger config](images/4-trigger-config.png)



\*\*Stress test command on Kali\*\*



!\[Kali stress test](images/5-kali-stress-test.png)



\## Troubleshooting notes



\*\*Kali had no network (`NO-CARRIER`, unreachable gateway).\*\* The VMware NAT network (VMnet8) was using `192.168.1.0/24`, the same range as the home router, which caused a conflict. The `VMware NAT Service` was also stopped. Fix: start the NAT service and change the VMnet8 subnet to `192.168.80.0/24` in the Virtual Network Editor, then reboot the VM.



\*\*Zabbix server could not reach its own agent.\*\* The default host interface pointed to `127.0.0.1`, but the agent runs in a different container. Fix: connect by DNS name `agent`.



\## Tech stack



Zabbix 7.0 LTS, Docker Compose, PostgreSQL 16, Zabbix Agent 2, Kali Linux, VMware Workstation, Windows 11 (WSL2 backend)



\## Possible next steps



\- Telegram/email alerting through Zabbix media types

\- Grafana dashboard using the Zabbix data source (a Grafana container is already defined in the compose file but not configured)

\- SNMP monitoring for network devices

