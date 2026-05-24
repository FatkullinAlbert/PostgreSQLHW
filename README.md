# PostgreSQLHW
Домашнее задание на тему "Работа с PostgreSQL"
Задание:
Что нужно сделать?
настроить hot_standby репликацию с использованием слотов
настроить правильное резервное копирование
Для начала устанавливаем сервисы для выполнения нашего ДЗ: Vagrant, Ansible, Virtualbox
Установка Vagrant:
wget -O - https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(grep -oP '(?<=UBUNTU_CODENAME=).*' /etc/os-release || lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
sudo apt update && sudo apt install vagrant
Установка Ansible:
apt install software-properties-common
add-apt-repository --yes --update ppa:ansible/ansible
apt install ansible
Установка Virtualbox:
apt install virtualbox
После установки пишем наши скрипты и Vagrantfile.
Делаем запуск и проверяем работу.
Репликация
Зайдите на node1
Создайте БД: CREATE DATABASE replica_test;
На node2 база replica_test должна появиться.
Проверьте состояние:
На node1: select * from pg_stat_replication;
На node2: select * from pg_stat_wal_receiver;
Резервное копирование
Зайдите на barman
Проверьте список бекапов: sudo -u barman barman list-backup node1
Убедитесь, что есть хотя бы один бекап.
Для теста восстановления удалите базу otus на node1, затем на barman выполните:
sudo -u barman barman recover node1 <backup_id> /var/lib/postgresql/14/main/ --remote-ssh-command "ssh postgres@192.168.57.11"
На node1 перезапустите PostgreSQL: systemctl restart postgresql. База otus восстановится.
Всё работает – задание выполнено.
