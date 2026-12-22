# 01. IP 할당

| VM | 인터페이스 | IP | 역할 |
|---|---|---|---|
| master | ens33 | 192.168.30.10/24 | control-plane |
| worker1 | ens33 | 192.168.30.11/24 | worker |
| worker2 | ens33 | 192.168.30.12/24 | worker |
| ops | ens33 | 192.168.30.20/24 | Ansible · DNS · NTP · CA · apt cache · Registry |
| mon | ens33 | 192.168.30.30/24 | Prometheus · Grafana · Alertmanager |
| Host PC | VMnet3 | 192.168.30.1/24 | 기본 게이트웨이 |

## hostname 설정

노드를 이름으로 구분할 수 있도록 VM마다 hostname을 지정하게 구성

master · worker1 · worker2 · ops · mon
```bash
sudo hostnamectl set-hostname master
```

## machine-id 재생성

VM을 복제해 machine-id가 모두 같았기 때문에, 노드를 서로 다른 기계로 인식하도록 재생성하게 구성

master · worker1 · worker2 · mon
```bash
sudo truncate -s 0 /etc/machine-id
sudo rm -f /var/lib/dbus/machine-id
sudo systemd-machine-id-setup
sudo rm -f /etc/ssh/ssh_host_*
sudo dpkg-reconfigure openssh-server
sudo reboot
```
