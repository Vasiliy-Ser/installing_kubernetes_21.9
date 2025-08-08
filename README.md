# Домашнее задание к занятию 21.9 «Установка Kubernetes» - Падеев Василий

### Цель задания

Установить кластер K8s.

### Чеклист готовности к домашнему заданию

1. Развёрнутые ВМ с ОС Ubuntu 20.04-lts.


### Инструменты и дополнительные материалы, которые пригодятся для выполнения задания

1. [Инструкция по установке kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/).
2. [Документация kubespray](https://kubespray.io/).

-----

### Задание 1. Установить кластер k8s с 1 master node

1. Подготовка работы кластера из 5 нод: 1 мастер и 4 рабочие ноды.
2. В качестве CRI — containerd.
3. Запуск etcd производить на мастере.
4. Способ установки выбрать самостоятельно.


### Решение:

Использовать буду ВМ ОС Ubuntu 24.04 в YC.  
Настройки на всех нодах.  
Изменим имена серверов:  
```
sudo hostnamectl set-hostname master-k8s   # на мастере
sudo hostnamectl set-hostname worker1      # на воркере 1
sudo hostnamectl set-hostname worker2      # на воркере 2
sudo hostnamectl set-hostname worker3      # на воркере 3
sudo hostnamectl set-hostname worker4      # на воркере 4
```
Добавим записи в /etc/hosts.  
Отключим swap:
```
sudo swapoff -a
sudo sed -i '/ swap / s/^/#/' /etc/fstab
```
Настройка sysctl (добавим в автозагрузку файловую систему overlay и модуль для сетевого фильтрации, включим обработку iptables для сетевого моста и маршрутизацию IPv4):  
```
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF

sudo modprobe overlay
sudo modprobe br_netfilter

cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.ipv4.ip_forward                 = 1
net.bridge.bridge-nf-call-ip6tables = 1
EOF

sudo sysctl --system
```
Установка containerd:  
```
sudo apt install -y containerd
sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml > /dev/null
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml
sudo systemctl restart containerd
sudo systemctl enable containerd
```
Установка Kubernetes:  
```
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.30/deb/Release.key | \
  sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] \
https://pkgs.k8s.io/core:/stable:/v1.30/deb/ /" | \
  sudo tee /etc/apt/sources.list.d/kubernetes.list

sudo apt update
sudo apt install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl
```
Инициализация Master-ноды. Адреса apiserver и control-plane-endpoin будем использовать внутренний IP-адрес интерфейса.  
```
sudo kubeadm init \
  --apiserver-advertise-address=10.0.1.8: \
  --pod-network-cidr=10.244.0.0/16 \
  --apiserver-cert-extra-sans=cluster.example.local \
  --control-plane-endpoint=10.0.1.8: \
  --cri-socket unix:///run/containerd/containerd.sock
```
Настройка kubectl на master:  
```
mkdir -p ~/.kube
sudo cp -i /etc/kubernetes/admin.conf ~/.kube/config
sudo chown $(id -u):$(id -g) ~/.kube/config
```
На каждой воркер-ноде выполни команду join, которую kubeadm выдал после init. Попробуем посмотреть другие ноды в кластере:
![answer1](https://github.com/Vasiliy-Ser/installing_kubernetes_21.9/blob/c3c2165a2dc5582179169227bf6a35680d679f2f/png/1.png)  

Теперь проверим на мастер ноде:
![answer2](https://github.com/Vasiliy-Ser/installing_kubernetes_21.9/blob/c3c2165a2dc5582179169227bf6a35680d679f2f/png/2.png)


## Дополнительные задания (со звёздочкой)

**Настоятельно рекомендуем выполнять все задания под звёздочкой.** Их выполнение поможет глубже разобраться в материале.   
Задания под звёздочкой необязательные к выполнению и не повлияют на получение зачёта по этому домашнему заданию. 

------
### Задание 2*. Установить HA кластер

1. Установить кластер в режиме HA.
2. Использовать нечётное количество Master-node.
3. Для cluster ip использовать keepalived или другой способ.

### Правила приёма работы

1. Домашняя работа оформляется в своем Git-репозитории в файле README.md. Выполненное домашнее задание пришлите ссылкой на .md-файл в вашем репозитории.
2. Файл README.md должен содержать скриншоты вывода необходимых команд `kubectl get nodes`, а также скриншоты результатов.
3. Репозиторий должен содержать тексты манифестов или ссылки на них в файле README.md.
