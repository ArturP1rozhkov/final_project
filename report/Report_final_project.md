# Итоговый проект: инфраструктура в Yandex Cloud

## Оглавление

- [Об отчете](#об-отчете)
- [1. Задание и рамки](#1-задание)
- [2. Архитектурное решение](#2-архитектурное-решение)
- [3. Итоговая схема](#3-итоговая-схема)

**[Часть I. Подготовка и инфраструктура](#часть-i-подготовка-и-инфраструктура)**

- [4. Сетевой слой и правила доступа](#4-сетевой-слой-и-правила-доступа)
- [5. Модуль bootstrap](#5-модуль-bootstrap-аккаунты-ключи-и-бакет-для-стейтов)
- [6. Модуль infra](#6-модуль-infra-сеть-правила-реестр-и-адреса-входа)
- [7. Модуль compute](#7-модуль-compute-виртуальные-машины-и-балансировщик)

**[Часть II. Кластер](#часть-ii-кластер)**

- [8. Установка Kubernetes через kubespray](#8-установка-kubernetes-через-kubespray)

**[Часть III. Приложение и мониторинг](#часть-iii-приложение-и-мониторинг)**

- [9. Тестовое приложение и его образ](#9-тестовое-приложение-и-его-образ)
- [10. Манифесты Kubernetes](#10-манифесты-kubernetes-для-приложения)
- [11. Установка и настройка мониторинга](#11-установка-и-настройка-мониторинга)

**[Часть IV. CI/CD](#часть-iv-cicd)**

- [12. CI/CD: два пайплайна](#12-cicd-два-пайплайна)

**[Часть V. Проверки](#часть-v-проверки)**

- [13. Проверки работоспособности](#13-проверки-работоспособности)

**[Часть VI. Экономика и снос](#часть-vi-экономика-и-снос)**

- [14. Экономика стенда](#14-экономика-стенда)
- [15. Инструкция по сносу инфраструктуры](#15-инструкция-по-сносу-инфраструктуры)

**[Часть VII. Выводы](#часть-vii-выводы)**

- [16. Ограничения и выводы](#16-ограничения-и-выводы)

---


## Об отчете

Отчёт описывает ход работы по дипломному практикумуму в Yandex.Cloud  от выбора и развертывания, до сноса инфраструктуры. Содержимое всех файлов в репозиториях в тексте, в том порядке, в котором создавались, с комментариями о назначении и решениях. Скриншоты в соответствующих разделах.

Репозитории:

| Репозиторий         | Содержимое                                                                                              |
| ------------------- | ------------------------------------------------------------------------------------------------------- |
| `final_project`     | Terraform (bootstrap, infra, compute), конфигурация kubespray, манифесты Kubernetes, workflow terraform |
| `final-project-app` | тестовое приложение: nginx со статикой, Dockerfile, workflow сборки                                     |

Оба репозитория публичные, хранятся на GitHub. Секреты в коде отсутствуют, доступы вынесены в GitHub Actions Secrets.

## 1. Задание
https://github.com/netology-code/devops-diplom-yandexcloud

### 1.1 Краткое изложение задачи:

- Подготовить облачную инфраструктуру в Yandex Cloud при помощи Terraform: сервисный аккаунт с достаточными, но не избыточными правами; backend для стейта в S3-бакете; отдельные папки для конфигурации аккаунта, бакета и для основной инфраструктуры;  VPC с подсетями в разных зонах; готовность `terraform apply` и `terraform destroy` без ручных действий.
- Запустить и сконфигурировать Kubernetes-кластер. Рекомендуемый вариант - самостоятельная установка на три и более виртуальных машин, например kubespray. Альтернатива - managed-кластер Yandex Cloud.
- Подготовить тестовое приложение в отдельном git-репозитории: nginx со статикой и Dockerfile. Собрать образ и положить в Container Registry.
- Мониторинг: Prometheus, Grafana, Alertmanager, node-exporter.
- Задеплоить приложение. Обеспечить HTTP-доступ на 80 порту к приложению и к Grafana, а также дашборды с состоянием кластера.
- Настроить деплой инфраструктуры из pipeline: Atlantis, Terraform Cloud, GitHub Actions или автоматический запуск terraform из CI/CD при коммите в main.
- Настроить CI/CD приложения: сборка образа при коммите, деплой при создании тега.

### 1.2 Ограничения и квоты облака на момент выполнения задания 

**Квоты каталога.** 

| Квота | Значение | Следствие |
|---|---|---|
| SSD-диски | 10 ГБ на зону | ноды на HDD, бастион на SSD |
| HDD-диски | 20 ГБ на зону | по одной ВМ на зону, диск 20 ГБ |
| Статические IP | 2 | бастион + один адрес балансировщика |
| RAM | 16 ГБ на зону | 8 ГБ на ВМ, по одной в зоне |
| Облачные сети | 2 | старую сеть из домашних заданий пришлось удалить |
| Подсети | 12 | хватило с запасом |

**Регион.** Зона `ru-central1-b` не использовалась из-за атаки в октябре 2026 года и вывода ее из строя. Поэтому кластер размещён в зонах `ru-central1-a`, `ru-central1-d`, `ru-central1-e`.

---
## 2. Архитектурное решение

### 2.1 Общая идея

Инфраструктура разделена на три корневых модуля Terraform, у каждого своё состояние:

```
bootstrap:   сервисные аккаунты, роли, KMS-ключ, бакет для стейтов
infra:       сеть, подсети, NAT-шлюз, маршруты, группы безопасности,
             реестр образов, два резервных адреса (bastion, alb)
compute:     ВМ бастиона, мастера и двух нод; балансировщик целиком:
             целевая группа, два бэкенда с healthcheck, роутер,
             виртуальный хост, слушатель; шаблоны cloud-init и ssh_config
```

Вне Terraform остаётся три вещи:

```
compute/ansible     ansible-конфигурация установки кластера: run.sh,
                    шаблон инвентаря, group_vars, генерируемый ssh_config
k8s/                манифесты приложения и values мониторинга
final-project-app   исходники приложения и Dockerfile, отдельный репозиторий
```

Приложение и мониторинг Terraform не создаёт. Манифесты приложения и `values` мониторинга лежат в каталоге `k8s/` инфраструктурного репозитория, исходники приложения и `Dockerfile` - в отдельном репозитории `final-project-app`. В кластер они попадают образом из реестра Yandex Cloud и через `Helm`.

### 2.2 О выборе решений по Terraform и разделению состояний

| Рассмотренные варианты                    | Плюсы                                                                                 | Минусы                                                                     | Решение   |
| ----------------------------------------- | ------------------------------------------------------------------------------------- | -------------------------------------------------------------------------- | --------- |
| Один стейт на всё                         | один `apply`, нет связи между модулями                                                | `destroy` сносит всё, включая сеть и бакет со стейтом; риск удалить лишнее | отклонено |
| Workspaces                                | один код, разные состояния                                                            | конфигурация должна поддерживать оба режима, появляются переключатели      | отклонено |
| Три корневых модуля с разными состояниями | область разрушения ограничена папкой; вычислительное пересоздаётся сколько угодно раз | нужен `terraform_remote_state` или data-источники для связи                | принято   |

Состояния распределены так: 
- `bootstrap` - локальный terraform.tfstate, бакет создаётся этим же модулем 
- `infra` - s3://final-project-tfstate-.../infra/terraform.tfstate 
- `compute` - s3://final-project-tfstate-.../compute/terraform.tfstate
  
  Связь между модулями сделана через `terraform_remote_state`: `compute` читает из состояния `infra` идентификаторы сети и подсетей, групп безопасности и оба резервных адреса: `network_id, subnet_ids`, `bastion_sg_id`, `k8s_sg_id`, `alb_sg_id`, `bastion_ip`, `alb_ip`.

Связь по идентификаторам, а не по именам ресурсов. Порядок применения: сначала `infra`, затем `compute`.
### 2.3 Backend для состояния

| Вариант                 | Плюсы                                                   | Минусы                                                                    | Решение                         |
| ----------------------- | ------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------- |
| Локальный стейт         | просто                                                  | стейт живёт на одной машине, не годится для CI                            | только для `bootstrap`          |
| Terraform Cloud         | готовый UI, блокировки                                  | внешний сервис, требует аккаунта и VPN                                    | отклонено                       |
| S3-бакет в Yandex Cloud | данные в том же облаке, версионирование, шифрование KMS | нет блокировок состояния (Object Storage не поддерживает условную запись) | принято для `infra` и `compute` |

Блокировка через `use_lockfile` не используется: при попытке `terraform apply` `Object Storage` вернул `AccessDenied` на объект `*.tflock`. Официальный способ блокировки в Yandex Cloud - отдельная база YDB, что для учебного стенда избыточно (https://yandex.cloud/ru/docs/tutorials/infrastructure-management/terraform-state-lock). Принял правило: одновременно применяет конфигурацию один оператор (работал с репозиториями только с одного устройства).

У `bootstrap` состояние локальное: бакет создаётся этим же модулем, поэтому хранить его состояние в ещё не созданном бакете нельзя.

### 2.4 Kubernetes: kubespray или managed

| Критерий                 | Managed Service for Kubernetes            | Собственный кластер (kubespray)        |
| ------------------------ | ----------------------------------------- | -------------------------------------- |
| Соответствие заданию     | альтернативный вариант                    | рекомендуемый вариант                  |
| Работы по Terraform      | кластер и группа нод, около `150` строк   | ВМ, группы безопасности, `cloud-init`  |
| Работы вне Terraform     | `get-credentials`                         | `ansible`-инвентарь, плейбук, `CNI`    |
| Отладка                  | журналов мастера нет, виден только статус | полный лог `ansible`, видно каждый шаг |
| Зависимость от платформы | высокая                                   | низкая: ВМ создаются быстро            |

Сначала решил managed: региональный мастер, три ноды, `KMS` для секретов. Кластер не поднялся: долго висел в состоянии `PROVISIONING`, затем операция создания была прервана платформой с ошибкой `multiple operations on the same target`, а удаление зависло в `DELETING`. Пользовательского журнала провижининга у managed-мастера нет, поэтому причину исключал перебором: проверял зоны, группы безопасности, права сервисных аккаунтов, доступ к `KMS`, результат нулевой. Тикет в поддержку, невнятный ответ.

В итоге выбрал рекомендуемый заданием вариант: три виртуальные машины и `kubespray`. Плюс:  предсказуемость, видимость ошибок в логе плейбука, а состояние кластера живёт на дисках, которые контролируются.

### 2.5 Сеть: решил сделать кластер приватным с доступом через бастион

| Варианты                                                                    | Плюсы                                            | Минусы                                                              | Решение   |
| --------------------------------------------------------------------------- | ------------------------------------------------ | ------------------------------------------------------------------- | --------- |
| Публичные IP на всех узлах                                                  | просто, прямой `ssh` и доступ к API              | каждая нода видна из интернета, широкие правила безопасности, квоты | отклонено |
| Приватные узлы, `NAT` для исходящего трафика, `ALB` и бастион для входящего | наружу только две точки: балансировщик и бастион | нужен `NAT`-шлюз, `ssh` через `jump host`, отдельный балансировщик  | принято   |

Исходящий трафик узлов идёт через `NAT`-шлюз (`shared_egress_gateway`): узлам нужно скачивать пакеты и образы из реестра, но публичные адреса им не требуются. Входящий трафик разделён: приложение и Grafana доступны только через `ALB` на `80` порту, администрирование - только через бастион, у которого единственный публичный адрес в этой схеме.

### 2.6 Балансировщик: ALB или NLB

| Критерий                                     | Network Load Balancer (L4)               | Application Load Balancer (L7)            |
| -------------------------------------------- | ---------------------------------------- | ----------------------------------------- |
| Маршрутизация по путям                       | нет, нужен `ingress`-контроллер          | есть, из коробки                          |
| Адрес источника для целей                    | адрес клиента, сохраняется               | адреса балансировщика                     |
| Правило безопасности на `NodePort`           | приходится открывать `0.0.0.0/0`         | можно сузить до группы безопасности `ALB` |
| Публикация двух сервисов на одном порту `80` | нет, нужны отдельные порты или `ingress` | есть, через пути `/` и `/grafana`         |
| Компоненты                                   | `NLB` + `ingress-nginx`                  | только `ALB`                              |
| Стоимость в Yandex Cloud                     | ниже                                     | выше                                      |

Сперва пробовал `NLB` плюс `ingress-nginx`. Он упёрся в особенность `L4`: `NLB` передаёт трафик с сохранением адреса клиента, поэтому healthcheck'и проходят, они идут из служебных диапазонов, а пользовательский трафик режется правилом, где разрешены только эти диапазоны. Пришлось бы открывать `NodePort` на весь интернет.

Выбран `ALB`: он терминирует `HTTP`, сам маршрутизирует `/` и `/grafana`, а к целям ходит со своих адресов. Это позволило сузить правило на нодах до «только от группы безопасности балансировщика» и отказаться от `ingress`-контроллера как отдельного компонента. Дополнительно `ALB` решил задачу публикации двух сервисов на одном порту `80`: приложение и Grafana различаются путём запроса.

### 2.7 Мониторинг

| Варианты                         | Плюсы                                                                                                                   | Минусы                                     | Решение   |
| -------------------------------- | ----------------------------------------------------------------------------------------------------------------------- | ------------------------------------------ | --------- |
| `kube-prometheus`, raw-манифесты | полный контроль                                                                                                         | много файлов, ручной порядок применения    | отклонено |
| Набор чартов `Bitnami`           | модульность                                                                                                             | несколько релизов, ручная сборка дашбордов | отклонено |
| `kube-prometheus-stack`          | оператор, `Prometheus`, `Alertmanager`, `Grafana`, `node-exporter`, `kube-state-metrics` и `25` дашбордов одним релизом | большой чарт, требует ресурсов             | принято   |

Кастомизация минимальна и обоснована имеющимися квотами **Yandex Cloud**: retention `6h`, потому что диск ноды `20 ГБ` и отдельный `PVC` не выделяется; Grafana опубликована через `NodePort 30081`, чтобы до неё дошёл `ALB`; отключён сбор метрик с `kube-proxy`, `etcd`, `controller-manager` и `scheduler`, потому что на `kubespray` они слушают `127.0.0.1` и снаружи недоступны; отключён `ServiceMonitor` самой Grafana, потому что в образе `13.x` метрики не отдаются по ожидаемому пути и цель висела бы в состоянии `down`. Как вариант, чтобы включать их надо поменять параметры запуска control plane и настраивать TLS-авторизацию для 10257 и 10259, состояние кластера полностью покрывают `node-exporter`, `kube-state-metrics`, `kubelet` и `kube-apiserver`.

### 2.8 CI/CD и деплой в приватный кластер

| Вариант                        | Плюсы                                                                                      | Минусы                                                                                       | Решение   |
| ------------------------------ | ------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------- | --------- |
| `TeamCity` на отдельной ВМ     | опыт из домашних заданий                                                                   | ещё одна постоянная ВМ, обслуживание, квоты облака                                           | отклонено |
| `GitLab CI`                    | полноценный инструмент, свои раннеры                                                       | перенос репозиториев, интерфейс вне `GitHub`                                                 | отклонено |
| `GitHub Actions`               | репозитории уже на `GitHub`, бесплатно  для публичных репозиториев, один инструмент на всё | деплой в приватный кластер требует раннера внутри сети                                       | принято   |
| SSH-деплой с облачного раннера | не нужен свой раннер                                                                       | в группе безопасности бастиона пришлось бы открыть `22` для адресов `GitHub`, а они меняются | отклонено |

API кластера не опубликован в интернет, поэтому облачный раннер `GitHub` до него не достучится. Для деплоя используется `self-hosted runner` на бастионе: он находится внутри `VPC`, имеет `kubeconfig` в `~/.kube/config` и сам подключается к `GitHub` по исходящему соединению. Это архитектурное решение для приватного кластера, а не обходной путь: при закрытом API любой деплой из CI должен выполняться изнутри сети. Раннер ставится штатным способом из официального дистрибутива `GitHub Actions`: скачивается архив `actions-runner-linux-x64`, регистрация выполняется через `./config.sh --unattended` с одноразовым токеном из настроек репозитория, служба ставится через `sudo ./svc.sh install` и `sudo ./svc.sh start`.

### 2.9 Итоговый набор компонентов

| Слой           | Компонент                                   | Назначение                             |
| -------------- | ------------------------------------------- | -------------------------------------- |
| Инфраструктура | Terraform, три модуля                       | воспроизводимое создание ресурсов      |
| Состояние      | S3-бакет с версионированием и `KMS`         | хранение стейтов `infra` и `compute`   |
| Сеть           | `VPC 10.10.0.0/16`, три подсети, `NAT`-шлюз | приватный кластер с исходящим доступом |
| Доступ         | бастион, статический IP                     | единственная точка `ssh`               |
| Балансировщик  | `ALB`, `HTTP/80`                            | публикация приложения и Grafana        |
| Кластер        | `kubespray`, `Kubernetes 1.31.4`, три ноды  | `control plane` и рабочие нагрузки     |
| Реестр         | `Yandex Container Registry`                 | хранение образов приложения            |
| Приложение     | `nginx` со статикой, `NodePort 30080`       | тестовое приложение                    |
| Мониторинг     | `kube-prometheus-stack`, `NodePort 30081`   | метрики, дашборды, алерты              |
| CI/CD          | `GitHub Actions` и `self-hosted runner`     | сборка, деплой, terraform pipeline     |

---


## 3. Итоговая схема

```mermaid
flowchart TB
    U["Пользователь"] -->|"HTTP 80"| ALB["ALB<br/>порт 80"]
    ADM["Администратор"] -->|"SSH 22"| BST["Бастион<br/>статический адрес"]

    subgraph VPC["VPC 10.10.0.0/16"]
        MST["master<br/>10.10.1.10<br/>зона a"]
        ND["node-d<br/>10.10.3.29<br/>зона d"]
        NE["node-e<br/>10.10.2.24<br/>зона e"]
        NAT["NAT-шлюз"]
    end

    ALB -->|"30080"| ND
    ALB -->|"30081"| ND
    ALB -->|"30080"| NE
    ALB -->|"30081"| NE
    BST -->|"22 и 6443"| MST
    BST -->|"22"| ND
    BST -->|"22"| NE
    MST --- ND
    MST --- NE
    ND --> NAT
    NE --> NAT
    NAT --> NET["Интернет"]

    GH["GitHub Actions"] -->|"push образа"| REG["Container Registry"]
    GH -->|"деплой по тегу"| RUN["self-hosted runner<br/>на бастионе"]
    RUN -->|"kubectl"| MST
    ND -->|"pull образа"| REG
    NE -->|"pull образа"| REG
```

Потоки трафика:

| Направление | Порт | Источник | Назначение |
|---|---|---|---|
| Пользователь -> приложение | `80` | интернет | `ALB` -> `NodePort 30080` на нодах |
| Пользователь -> Grafana | `80` | интернет | `ALB` -> `NodePort 30081` на нодах |
| Администратор -> бастион | `22` | домашний адрес (`admin_cidr`) | бастион |
| Администратор -> узлы | `22` | через бастион | `ssh` и `ansible` |
| Бастион -> API | `6443` | бастион | `kubectl`, деплой из CI |
| Узлы <-> узлы | любые | внутри кластера | `pod-to-pod`, `etcd`, `kubelet` |
| Узлы -> реестр | `443` | ноды | `pull` образов через `NAT`-шлюз |
| Узлы -> интернет | любые | ноды | пакеты и обновления через `NAT`-шлюз |
| Бастион -> GitHub | `443` | бастион | регистрация и обмен заданиями `runner` |

Публичных точек две: балансировщик для прикладного трафика и бастион для администрирования. `Control plane` в интернет не опубликован.

---
## Часть I. Подготовка и инфраструктура

## 4. Сетевой слой и правила доступа

### 4.1 Сеть, подсети и маршруты
#### файл `infra/network.tf`

```hcl
# 1. Сеть

resource "yandex_vpc_network" "this" {
  name = var.network_name
}

# 2. NAT-шлюз

resource "yandex_vpc_gateway" "nat" {
  name = "final-project-nat"

  shared_egress_gateway {}
}

resource "yandex_vpc_route_table" "private" {
  name       = "final-project-private"
  network_id = yandex_vpc_network.this.id

  static_route {
    destination_prefix = "0.0.0.0/0"
    gateway_id         = yandex_vpc_gateway.nat.id
  }
}

# 3. Подсети
resource "yandex_vpc_subnet" "this" {
  for_each = var.subnets

  name           = "${var.network_name}-${substr(each.key, -1, 1)}"
  zone           = each.key
  network_id     = yandex_vpc_network.this.id
  v4_cidr_blocks = [each.value]
  route_table_id = yandex_vpc_route_table.private.id
}
```

Подсети заданы картой «зона -> CIDR»:

```hcl
variable "subnets" {
  type = map(string)
  default = {
    "ru-central1-a" = "10.10.1.0/24"
    "ru-central1-d" = "10.10.3.0/24"
    "ru-central1-e" = "10.10.2.0/24"
  }
  description = "Subnet CIDR per availability zone"
}
```

#### Решения:
 - **Три зоны.** Рабочие нагрузки размещены в разных зонах: `master` в `ru-central1-a`, ноды в `ru-central1-d` и `ru-central1-e`, поэтому потеря одной зоны не останавливает приложение. `Control plane` при этом один, `etcd` на мастере в единственном экземпляре, поэтому потеря зоны `ru-central1-a` останавливает управление кластером. Для учебного стенда это допустимое ограничение, в продакшене нужны три мастера.
 - **`for_each` по карте зон.** Новая подсеть добавляется одной строкой в `default` переменной `subnets`, без копирования блока. Размещение нагрузок в новой зоне отдельный шаг: зона добавляется в `for_each` нод и в `allocation_policy` балансировщика.
 - **Маршрут по умолчанию в NAT-шлюз**. Узлы не имеют публичных адресов, но должны скачивать пакеты и образы. NAT-шлюз - управляемый сервис, не требует отдельной ВМ, в отличие от классического NAT-инстанса.

### 4.2 Группы безопасности
#### файл `infra/security-groups.tf`

```hcl
# 1. Группы безопасности

resource "yandex_vpc_security_group" "bastion" {
  name        = "bastion"
  description = "Bastion host"
  network_id  = yandex_vpc_network.this.id
}

resource "yandex_vpc_security_group" "k8s" {
  name        = "k8s"
  description = "Kubernetes master and nodes"
  network_id  = yandex_vpc_network.this.id
}

resource "yandex_vpc_security_group" "alb" {
  name        = "final-project-alb"
  description = "Application load balancer"
  network_id  = yandex_vpc_network.this.id
}

# 2. Правила бастиона

resource "yandex_vpc_security_group_rule" "bastion_ssh" {
  security_group_binding = yandex_vpc_security_group.bastion.id
  direction              = "ingress"
  description            = "SSH from admin"
  protocol               = "TCP"
  port                   = 22
  v4_cidr_blocks         = [var.admin_cidr]
}

resource "yandex_vpc_security_group_rule" "bastion_egress" {
  security_group_binding = yandex_vpc_security_group.bastion.id
  direction              = "egress"
  description            = "All outbound"
  protocol               = "ANY"
  v4_cidr_blocks         = ["0.0.0.0/0"]
}

# 3. Правила кластера. ssh только с бастиона

resource "yandex_vpc_security_group_rule" "k8s_ssh" {
  security_group_binding = yandex_vpc_security_group.k8s.id
  direction              = "ingress"
  description            = "SSH from bastion"
  protocol               = "TCP"
  port                   = 22
  security_group_id      = yandex_vpc_security_group.bastion.id
}

# доступ к API с бастиона

resource "yandex_vpc_security_group_rule" "k8s_api_bastion" {
  security_group_binding = yandex_vpc_security_group.k8s.id
  direction              = "ingress"
  description            = "Kubernetes API from bastion"
  protocol               = "TCP"
  port                   = 6443
  security_group_id      = yandex_vpc_security_group.bastion.id
}

# доступ к API внутри кластера

resource "yandex_vpc_security_group_rule" "k8s_api_self" {
  security_group_binding = yandex_vpc_security_group.k8s.id
  direction              = "ingress"
  description            = "Kubernetes API inside cluster"
  protocol               = "TCP"
  port                   = 6443
  predefined_target      = "self_security_group"
}

# pod-to-pod, etcd, kubelet и прочий служебный трафик

resource "yandex_vpc_security_group_rule" "k8s_self" {
  security_group_binding = yandex_vpc_security_group.k8s.id
  direction              = "ingress"
  description            = "Traffic inside cluster"
  protocol               = "ANY"
  predefined_target      = "self_security_group"
}

# ALB ходит к целям со своих адресов, поэтому источник это его группа безопасности

resource "yandex_vpc_security_group_rule" "k8s_app_nodeport" {
  security_group_binding = yandex_vpc_security_group.k8s.id
  direction              = "ingress"
  description            = "ALB to app NodePort"
  protocol               = "TCP"
  port                   = 30080
  security_group_id      = yandex_vpc_security_group.alb.id
}

resource "yandex_vpc_security_group_rule" "k8s_grafana_nodeport" {
  security_group_binding = yandex_vpc_security_group.k8s.id
  direction              = "ingress"
  description            = "ALB to grafana NodePort"
  protocol               = "TCP"
  port                   = 30081
  security_group_id      = yandex_vpc_security_group.alb.id
}

resource "yandex_vpc_security_group_rule" "k8s_egress" {
  security_group_binding = yandex_vpc_security_group.k8s.id
  direction              = "egress"
  description            = "All outbound"
  protocol               = "ANY"
  v4_cidr_blocks         = ["0.0.0.0/0"]
}

# 4. Правила балансировщика

resource "yandex_vpc_security_group_rule" "alb_ingress" {
  security_group_binding = yandex_vpc_security_group.alb.id
  direction              = "ingress"
  description            = "Public HTTP"
  protocol               = "TCP"
  port                   = 80
  v4_cidr_blocks         = ["0.0.0.0/0"]
}

resource "yandex_vpc_security_group_rule" "alb_egress" {
  security_group_binding = yandex_vpc_security_group.alb.id
  direction              = "egress"
  description            = "All outbound"
  protocol               = "ANY"
  v4_cidr_blocks         = ["0.0.0.0/0"]
}
```

### 4.3 Что означает каждое правило

| Правило                | Направление     | Источник              | Зачем                                                    |
| ---------------------- | --------------- | --------------------- | -------------------------------------------------------- |
| `bastion_ssh`          | ingress `22`    | `admin_cidr`          | вход администратора, только с домашнего адреса           |
| `bastion_egress`       | egress any      | `0.0.0.0/0`           | пакеты, `GitHub` для раннера, `kubectl`                  |
| `k8s_ssh`              | ingress `22`    | группа `bastion`      | `ansible` и администрирование узлов только через бастион |
| `k8s_api_bastion`      | ingress `6443`  | группа `bastion`      | `kubectl` с бастиона и работа `self-hosted runner`       |
| `k8s_api_self`         | ingress `6443`  | `self_security_group` | `kubelet` и локальный прокси на нодах ходят к API        |
| `k8s_self`             | ingress any     | `self_security_group` | трафик между нодами: `etcd`, `kubelet`,  Calico          |
| `k8s_app_nodeport`     | ingress `30080` | группа `alb`          | трафик балансировщика к приложению                       |
| `k8s_grafana_nodeport` | ingress `30081` | группа `alb`          | трафик балансировщика к Grafana                          |
| `k8s_egress`           | egress any      | `0.0.0.0/0`           | скачивание образов и пакетов через `NAT`                 |
| `alb_ingress`          | ingress `80`    | `0.0.0.0/0`           | публичная точка входа                                    |
| `alb_egress`           | egress any      | `0.0.0.0/0`           | healthcheck'и и трафик к нодам, их адреса меняются       |
#### Особенности решений:

- **Источник - группа безопасности, а не CIDR.** Для ssh на узлы и для NodePort источником указана группа `bastion` или `alb`, а не диапазон адресов. Адреса ВМ меняются при пересоздании, привязка к группе остаётся корректной. Также удобнее читаются сами правила, как схема: «с бастиона можно», «от балансировщика можно».

- **`self_security_group` вместо перечисления адресов.** Внутрикластерный трафик разрешён правилом с предопределённой целью `self_security_group`: оно разрешает трафик между всеми интерфейсами, входящими в эту же группу. Это покрывает и трафик Calico между нодами, и обращения `kubelet` к API. Перечислять подсети и следить за их изменением не нужно.

- **Широкий ingress только на балансировщике.** `0.0.0.0/0` на 80 порту ALB - это публичная точка входа, иначе приложение не будет доступно из интернета. На узлах широких правил нет: 30080 и 30081 пускают только от группы безопасности ALB, а узлы приватные, поэтому обойти балансировщик нельзя.

### 4.4 Проверка связности

Проверки выполняются по мере раскатки, потому что зависят от готовности ресурсов:

- доступ по ssh и исходящий трафик - после `compute`, раздел 7.12;
- API и ноды кластера - после `kubespray`, раздел 8.9;
- приложение через `NodePort` и `ALB` - после его деплоя, раздел 10.4;
- Grafana через `ALB` - после мониторинга, раздел 11.6.

Сводная таблица - в главе 13.

---
### 4.5 Настройка Terraform на рабочей машине

Перед первым `terraform init` нужно настроить зеркало провайдеров. Файл `terraform.rc` лежит в корне репозитория `infra`. Настройка действует для всех трёх модулей, потому что `TF_CLI_CONFIG_FILE` читается при каждом `init`, независимо от папки. В CI файл не нужен: GitHub-раннер находится вне блокировки и скачивает провайдеры напрямую.

```hcl
provider_installation {
  network_mirror {
    url     = "https://terraform-mirror.yandexcloud.net/"
    include = ["registry.terraform.io/*/*"]
  }

  direct {
    exclude = ["registry.terraform.io/*/*"]
  }
}
```

Подключается он переменной окружения:

```bash
export TF_CLI_CONFIG_FILE=/srv/projects/final_project/final_project/terraform.rc
```

либо симлинком на стандартный путь, чтобы не задавать переменную в каждом терминале:

```bash
ln -sfn /srv/projects/final_project/final_project/terraform.rc ~/.terraformrc
```

Как читается конфигурация: всё, что относится к `registry.terraform.io`, скачивается с зеркала Yandex Cloud, всё остальное - напрямую. Правило `direct` с `exclude` нужно, чтобы Terraform не пытался ходить в заблокированный реестр параллельно с зеркалом.

![](<Pasted image 20261128224343.png>)

### 4.6 Связность рабочей машины и облака

До первого `terraform apply` нужны два профиля CLI: владельца и сервисного аккаунта. Владельцем создаётся аккаунт и выдаются роли, сервисным аккаунтом работает Terraform и все дальнейшие команды.

**Профиль владельца.** OAuth-токен вводится один раз:

```bash
yc config profile create user
yc config set token "<OAUTH_TOKEN>"
yc config set cloud-id b1g3g3a6ro9rr9hd0mvm
yc config set folder-id b1grsjmidldjs2rmkgd0
yc config profile activate user
```

Токен выдаётся по ссылке:

```
https://oauth.yandex.ru/authorize?response_type=token&client_id=1a6990aa636648e9b2ef855fa7bec2fb
```

**Сервисный аккаунт.** Создаётся один раз, идентификатор записывается в `bootstrap/terraform.tfvars`:

```bash
yc iam service-account create --name tf-terraform

export SA_ID=$(yc iam service-account get --name tf-terraform --format json | jq -r .id)
echo "$SA_ID"

yc resource-manager folder add-access-binding b1grsjmidldjs2rmkgd0 \
  --role resource-manager.admin \
  --subject "serviceAccount:$SA_ID"

mkdir -p ~/.yc
yc iam key create --service-account-id "$SA_ID" --output ~/.yc/authorized_key.json
```

![](<Pasted image 20261128233003.png>)

**Профиль сервисного аккаунта.** Имя `sa-final` произвольное, оно отделяет рабочий профиль от профиля владельца:

```bash
yc config profile create sa-final
yc --profile sa-final config set service-account-key ~/.yc/authorized_key.json
yc --profile sa-final config set cloud-id b1g3g3a6ro9rr9hd0mvm
yc --profile sa-final config set folder-id b1grsjmidldjs2rmkgd0
yc config profile activate sa-final
```

**Проверка:**

```bash
yc config list
yc resource-manager folder list
yc resource-manager folder list-access-bindings b1grsjmidldjs2rmkgd0
```

В `config list` должно быть `service-account-key` и не быть `token`. Каталог должен читаться, а в привязках быть `resource-manager.admin` для нового аккаунта. 

![](<Pasted image 20261128233953.png>)

---

## 5. Модуль bootstrap: аккаунты, ключи и бакет для стейтов

### 5.1 Предназначение модуля и порядок применения

Модуль `bootstrap` создаёт то, что необходимо самому Terraform: сервисный аккаунт `tf-backend` и его статический ключ, ключ `KMS`, S3-бакет для состояний и привязки ролей для `tf-terraform`. Состояние модуля локальное, потому что бакет создаётся здесь же.

Сервисный аккаунт `tf-terraform`, роль `resource-manager.admin`, ключ и профиль CLI подготовлены в разделе 4.6. Идентификатор аккаунта записывается в `bootstrap/terraform.tfvars`:

```hcl
tf_sa_id = "ajetp0bavj9ovotld516"
```

Он не переносится между раскатками: если аккаунт удалён, при следующей подготовке создаётся новый, и идентификатор меняется.

Применение идёт в два шага. Первый выдаёт `tf-terraform` десять ролей из `local.tf_roles`, второй создаёт остальные ресурсы.

```bash
cd bootstrap
terraform init

# первый проход: роли самому tf-terraform
terraform apply -target=yandex_resourcemanager_folder_iam_member.tf_terraform

# пауза около минуты, пока IAM применится к сервисам
sleep 60

# второй проход: аккаунты, ключ, бакет
terraform apply
```

Если второй `apply` запустить сразу, он упадёт на `PermissionDenied`, потому что новая роль ещё не применилась. Проверка, что ручная роль на месте:

```bash
yc resource-manager folder list-access-bindings b1grsjmidldjs2rmkgd0
```

Файл `bootstrap/terraform.tfstate` в репозиторий не попадает, он закрыт `.gitignore`. Это единственное состояние, которое хранится не в бакете.

![](<Pasted image 20261128234534.png>)

![](<Pasted image 20261128234553.png>)

![](<Pasted image 20261128234921.png>)

![](<Pasted image 20261128234751.png>)

![](<Pasted image 20261128234824.png>)

![](<Pasted image 20261128234851.png>)
### 5.2 Содержимое файла  `bootstrap/main.tf`

```hcl
# 1. Роли tf-terraform

# первые три нужны самому bootstrap: ими он создаёт аккаунты, бакет и ключ KMS
locals {
  tf_roles = toset([
    "iam.serviceAccounts.admin",
    "storage.admin",
    "kms.admin",
    "iam.serviceAccounts.user",
    "vpc.admin",
    "compute.admin",
    "k8s.admin",
    "container-registry.admin",
    "load-balancer.admin",
    "alb.admin",
  ])
}

resource "yandex_resourcemanager_folder_iam_member" "tf_terraform" {
  for_each  = local.tf_roles
  folder_id = var.folder_id
  role      = each.key
  member    = "serviceAccount:${var.tf_sa_id}"
}

# 2. Сервисный аккаунт для S3-бэкенда

resource "yandex_iam_service_account" "tf_backend" {
  name        = "tf-backend"
  description = "Terraform state backend"
  folder_id   = var.folder_id

  # при destroy привязки ролей удаляются последними, иначе tf-terraform теряет права на удаление аккаунтов и бакета
  depends_on = [yandex_resourcemanager_folder_iam_member.tf_terraform]
}

resource "yandex_iam_service_account_static_access_key" "tf_backend" {
  service_account_id = yandex_iam_service_account.tf_backend.id
  description        = "terraform backend"

  depends_on = [yandex_resourcemanager_folder_iam_member.tf_terraform]
}

# 3. KMS

resource "yandex_kms_symmetric_key" "state" {
  name              = var.kms_key_name
  description       = "Terraform state bucket encryption"
  default_algorithm = "AES_128"
  rotation_period   = "8760h"

  depends_on = [yandex_resourcemanager_folder_iam_member.tf_terraform]
}

# ключ нужен tf-backend для записи стейта в бакет
resource "yandex_kms_symmetric_key_iam_binding" "encrypters" {
  symmetric_key_id = yandex_kms_symmetric_key.state.id
  role             = "kms.keys.encrypterDecrypter"

  members = [
    "serviceAccount:${yandex_iam_service_account.tf_backend.id}",
  ]

  depends_on = [yandex_resourcemanager_folder_iam_member.tf_terraform]
}

# 4. Бакет со стейтами

resource "yandex_storage_bucket" "state" {
  bucket    = var.state_bucket_name
  folder_id = var.folder_id

  # бакет с версионированием иначе не удаляется: к моменту сноса bootstrap состояния infra и compute уже не нужны
  force_destroy = true

  versioning {
    enabled = true
  }

  server_side_encryption_configuration {
    rule {
      apply_server_side_encryption_by_default {
        sse_algorithm     = "aws:kms"
        kms_master_key_id = yandex_kms_symmetric_key.state.id
      }
    }
  }

  anonymous_access_flags {
    read        = false
    list        = false
    config_read = false
  }

  depends_on = [yandex_resourcemanager_folder_iam_member.tf_terraform]
}

# storage.editor только на этот бакет, на каталог роли нет
resource "yandex_storage_bucket_iam_binding" "tf_backend" {
  bucket = yandex_storage_bucket.state.bucket
  role   = "storage.editor"

  members = [
    "serviceAccount:${yandex_iam_service_account.tf_backend.id}",
  ]

  depends_on = [yandex_resourcemanager_folder_iam_member.tf_terraform]
}
```

### 5.3 Содержимое файла `bootstrap/variables.tf`

```hcl

# Мои идентификаторы каталога и зоны не секретные и не меняются между раскатками, поэтому хранятся в default

variable "cloud_id" {
  type        = string
  default     = "b1g3g3a6ro9rr9hd0mvm"
  description = "Yandex Cloud ID"
}

variable "folder_id" {
  type        = string
  default     = "b1grsjmidldjs2rmkgd0"
  description = "Yandex Cloud Folder ID"
}

variable "default_zone" {
  type        = string
  default     = "ru-central1-a"
  description = "Availability zone"
}

# имя бакета задано при создании, менять его без пересоздания нельзя 

variable "state_bucket_name" {
  type        = string
  default     = "final-project-tfstate-b1g3g3a6ro9rr9hd0mvm"
  description = "Object Storage bucket for Terraform state"
}

# аккаунт создаётся вручную, вводится в terraform.tfvars
variable "tf_sa_id" {
  type        = string
  description = "Existing tf-terraform service account ID"
}

variable "kms_key_name" {
  type        = string
  default     = "final-project-state"
  description = "KMS key for state bucket encryption"
}
```

Первая группа переменных - идентификаторы каталога, зоны и имя бакета. У них есть значения по умолчанию, потому что они не являются секретами не меняются между раскатками. Вторая - `tf_sa_id`. Аккаунт создаётся вручную, его идентификатор вводится в `terraform.tfvars`, поэтому значения по умолчанию нет.

### 5.4 Комментарий к решениям (текстом, помимо комментаиев в коде)

- **Роли выдаются циклом `for_each`.** Список ролей собран в `locals`, привязки создаются по одной на роль. Иначе отдельные блоки пришлось бы копировать десять раз, а добавление роли означало бы правку в нескольких местах. 

- **Ключ `KMS` один, ключ шифрует бакет со стейтами. В `encrypters` указан только `tf-backend`. Больше никто к бакету не обращается. Роль выдана на ключ, а не на каталог, поэтому аккаунт не может пользоваться другими ключами.

- **Бакет с версионированием и шифрованием**, поэтому случайная перезапись стейта не уничтожает историю. Шифрование через `KMS` - прочитать содержимое может только аккаунт с ролью на ключ. Публичный доступ закрыт.

- **`storage.editor` выдан на бакет. ** Аккаунт `tf-backend` не должен видеть другие бакеты в каталоге. Принцип минимальных прав, как и с ключом `KMS`.

- **Аккаунтов для кластера нет.** В варианте с managed-кластером нужны были бы сервисные аккаунты для мастера и нод. При установке через `kubespray` узлы работают как обычные ВМ, а образы тянет `containerd` с ключом из секрета Kubernetes, поэтому отдельные аккаунты не создаются.

### 5.5 Зачем привязка к ключу KMS

`tf-backend` пишет состояние в бакет, зашифрованный ключом `KMS`. Одной роли `storage.editor` на бакет недостаточно. Для записи объекта нужна ещё роль `kms.keys.encrypterDecrypter` на сам ключ. Если привязки нет, `terraform apply` в `infra` падает на сохранении состояния:

```
failed to upload state: operation error S3: PutObject ... AccessDenied
```

Object Storage при этом не уточняет, какой именно роли не хватает, поэтому ошибка выглядит как проблема прав на бакет, хотя роль на бакет уже есть.

Поэтому в `bootstrap` привязку создал заранее:

```hcl
resource "yandex_kms_symmetric_key_iam_binding" "encrypters" {
  symmetric_key_id = yandex_kms_symmetric_key.state.id
  role             = "kms.keys.encrypterDecrypter"

  members = [
    "serviceAccount:${yandex_iam_service_account.tf_backend.id}",
  ]
}
```

При штатной раскатке этот шаг уже выполнен, и `infra` пишет состояние без ошибок. Если привязку убрать или создать бакет вручную без неё, `apply` упадёт.

Если ошибка всё же возникла надо добавить привязку и загрузить сохранённое состояние.

```bash
cd /srv/projects/final_project/final_project/infra
terraform state push errored.tfstate
terraform state list
```

`terraform state push` нужен потому, что Terraform при неудачной записи оставляет состояние в локальном `errored.tfstate`. После загрузки `terraform state list` показывает созданные ресурсы, а `plan` - расхождение по незавершённым изменениям.

---
## 6. Модуль /infra: сеть, правила, реестр и адреса входа

### 6.1 Состав модуля 

`infra` - инфраструктура, которая живёт всё время работы стенда. В неё входят:

```
сеть и подсети              инфраструктурная основа
маршрутизация через NAT      исходящий доступ для приватных ВМ
группы безопасности          правила доступа
реестр образов              постоянное хранилище артефактов
резервные статические IP     адреса входа: бастион и балансировщик
```

Сеть, правила, реестр и адреса - сущности, сгруппированные по жизненному циклу. Создаются один раз и переживают пересоздание виртуальных машин, кластера и балансировщика. Если перенести ip-адреса в `compute`, то `terraform destroy` в этом модуле их освободит, и после новой раскатки входные точки изменятся.

Балансировщик описан  в `compute`, потому что его целевая группа ссылается на приватные адреса нод. Если перенести `ALB` в `infra`, получится цикл: `infra` начнёт читать состояние `compute`, а `compute` уже читает состояние `infra`. Зависимость направлена в одну сторону, `infra` о `compute` не знает, так как раскатывается первой.

### 6.2 Порядок применения и контракт между модулями

Параметры бэкенда вынесены в отдельный файл `.backend.hcl`: в них статический ключ доступа к бакету, а такие значения в репозитории не хранятся. В `providers.tf` остаётся пустой блок `backend "s3" {}`, значения подставляет `terraform init`.

Файл собирается из выходов `bootstrap`:

```bash
cat > infra/.backend.hcl <<EOF
bucket     = "$(terraform -chdir=bootstrap output -raw bucket)"
key        = "infra/terraform.tfstate"
region     = "ru-central1"                                                     # не ru-central1-a 
access_key = "$(terraform -chdir=bootstrap output -raw access_key)"
secret_key = "$(terraform -chdir=bootstrap output -raw secret_key)"

endpoints = {
  s3 = "https://storage.yandexcloud.net"
}

skip_region_validation      = true
skip_credentials_validation = true
skip_requesting_account_id  = true
skip_s3_checksum            = true
EOF
```

Флаг `-backend-config` нужен только на `init`: он записывает параметры в локальную конфигурацию бэкенда. `plan` и `apply` работают уже без него.

```bash
cd infra
terraform init -backend-config=.backend.hcl
terraform plan
```

![](<Pasted image 20261129000120.png>)


Выходные значения /`infra` будут применены в /`compute`. Читаются они через `terraform_remote_state`:

```hcl
data "terraform_remote_state" "infra" {
  backend = "s3"

  config = {
    bucket     = var.state_bucket
    key        = "infra/terraform.tfstate"
    region     = "ru-central1"
    access_key = var.state_access_key
    secret_key = var.state_secret_key

    endpoints = {
      s3 = "https://storage.yandexcloud.net"
    }

    skip_region_validation      = true
    skip_credentials_validation = true
    skip_requesting_account_id  = true
    skip_s3_checksum            = true
  }
}
```

Если запустить `compute` раньше `infra`, он упадёт с ошибкой `Unsupported attribute`:, так как в состоянии `infra` ещё нет выходных значений `bastion_ip` и `alb_ip`.

### 6.3 Содержимое файла `infra/providers.tf`

```hcl
terraform {
  required_version = ">= 1.12.0"

  required_providers {
    yandex = {
      source  = "yandex-cloud/yandex"
      version = ">= 0.204.0"
    }
  }

  # параметры бэкенда передаются файлом: terraform init -backend-config=.backend.hcl
  backend "s3" {}
}

provider "yandex" {
  cloud_id                 = var.cloud_id
  folder_id                = var.folder_id
  zone                     = var.default_zone
  service_account_key_file = pathexpand("~/.yc/authorized_key.json")
}
```

- Провайдер авторизуется ключом сервисного аккаунта, а не `OAuth`-токеном пользователя. В `GitHub Actions` этот же ключ приходит из секрета, workflow записывает его в `~/.yc/authorized_key.json`, поэтому конфигурация одинакова локально и в CI.

- `pathexpand` раскрывает `~` в домашний каталог текущего пользователя. Без него Terraform не найдёт файл, если запускать из другого каталога или из-под другого пользователя.

- Блок `backend "s3" {}` пустой, так как `bucket`, `key` и ключи доступа подставляет `terraform init` из `.backend.hcl`. В самом `providers.tf` секретов нет, поэтому файл можно хранить в репозитории.

- Ограничение версии провайдера задано диапазоном `>= 0.204.0`. Версия Terraform в CI зафиксирована отдельно, в workflow: `1.17.0`.

### 6.4 Содержимое файла `infra/variables.tf`

```hcl
variable "cloud_id" {
  type        = string
  default     = "b1g3g3a6ro9rr9hd0mvm"
  description = "Yandex Cloud ID"
}

variable "folder_id" {
  type        = string
  default     = "b1grsjmidldjs2rmkgd0"
  description = "Yandex Cloud Folder ID"
}

variable "default_zone" {
  type        = string
  default     = "ru-central1-a"
  description = "Availability zone"
}

variable "network_name" {
  type        = string
  default     = "final-project-net"
  description = "VPC network name"
}

variable "subnets" {
  type = map(string)
  default = {
    "ru-central1-a" = "10.10.1.0/24"
    "ru-central1-d" = "10.10.3.0/24"
    "ru-central1-e" = "10.10.2.0/24"                # в предыдущие итерации 10.10.2.0 была зона ru-central1-b
  }
  description = "Subnet CIDR per availability zone"
}

variable "admin_cidr" {
  type        = string
  description = "Admin IP allowed to reach the bastion over SSH"
}

variable "registry_name" {
  type        = string
  default     = "final-project-registry"
  description = "Container Registry name"
}
```

- Значения `cloud_id`, `folder_id`, `default_zone` и `network_name` оставлены в `default`: это не секреты, они не меняются между раскатками.

- `subnets` заданы картой, чтобы одна и та же структура использовалась в `for_each` при создании подсетей, в `compute` при выборе подсети для ВМ и в `allocation_policy` балансировщика.

- `admin_cidr` намеренно без значения по умолчанию: адрес у каждого свой, он задаётся в `infra/terraform.tfvars` и из переменной репозитория в CI. В правилах безопасности это единственный источник, откуда разрешён `ssh` на бастион.

### 6.5 Содержимое файла `infra/addresses.tf`

```hcl
# резервные адреса точек входа живут дольше вычислительных ресурсов, поэтому лежат в infra, а не в compute

resource "yandex_vpc_address" "bastion" {
  name = "final-project-bastion"

  external_ipv4_address {
    zone_id = "ru-central1-a"
  }
}

resource "yandex_vpc_address" "alb" {
  name = "final-project-alb"

  external_ipv4_address {
    zone_id = "ru-central1-a"
  }
}
```

Оба адреса резервные: они создаются один раз и не освобождаются при `terraform destroy` в `compute`. Пока адрес существует, он тарифицируется, поэтому при полном сносе освобождается вместе с `infra`. Конкретные значения в коде не записаны, так как адрес выдаёт Yandex Cloude, он попадает в выходные значения `infra` и дальше используется как ссылка. В `compute` бастион получает адрес так:

```hcl
nat_ip_address = data.terraform_remote_state.infra.outputs.bastion_ip
```

Балансировщик - так:

```hcl
endpoint {
  ports = [80]

  address {
    external_ipv4_address {
      address = data.terraform_remote_state.infra.outputs.alb_ip
    }
  }
}
```


### 6.6 Содержимое файла `infra/registry.tf`

```hcl
# 1. Container Registry

resource "yandex_container_registry" "this" {
  name      = var.registry_name
  folder_id = var.folder_id
}
```

Реестр создан в `infra`, а не в `compute`, по той же причине, что и адреса. Образы должны переживать снос вычислительной части. Иначе после каждого `destroy` в `compute` образ пришлось бы собирать заново перед каждым этапом.

Идентификатор реестра используется в пути образа `cr.yandex/$REG/final-project-app` и в переменной `YC_REGISTRY_ID` для workflow сборки.

### 6.7 Содержимое файла `infra/outputs.tf`

```hcl
output "network_id" {
  value = yandex_vpc_network.this.id
}

output "subnet_ids" {
  value = { for zone, subnet in yandex_vpc_subnet.this : zone => subnet.id }
}

output "bastion_sg_id" {
  value = yandex_vpc_security_group.bastion.id
}

output "k8s_sg_id" {
  value = yandex_vpc_security_group.k8s.id
}

output "alb_sg_id" {
  value = yandex_vpc_security_group.alb.id
}

output "bastion_ip" {
  value = yandex_vpc_address.bastion.external_ipv4_address[0].address
}

output "alb_ip" {
  value = yandex_vpc_address.alb.external_ipv4_address[0].address
}

output "registry_id" {
  value = yandex_container_registry.this.id
}

output "registry_push_url" {
  value = "cr.yandex/${yandex_container_registry.this.id}"
}
```

`subnet_ids` отдаётся картой «зона - идентификатор». `compute` использует её для размещения ВМ по зонам и для `allocation_policy` балансировщика. Остальные выходы для `compute`: идентификаторы сети и групп безопасности нужны при создании ВМ и `ALB`, а `bastion_ip` и `alb_ip` используются в `nat_ip_address` и в слушателе балансировщика. 

### 6.8 Применение:

Перед `apply` план показывает  23 ресурса:

```
сеть                           1
NAT-шлюз                       1
таблица маршрутизации            1
подсети                        3
группы безопасности              3
правила безопасности            11
Yandex Container Registry     1
резервные адреса                2
```

```bash
terraform apply
```

![](<Pasted image 20261129000849.png>)

![](<Pasted image 20261129000941.png>)

![](<Pasted image 20261129000914.png>)


Проверка после `apply`:

```bash
terraform output
yc vpc subnet list
yc vpc security-group list
yc vpc address list
yc container registry list
```

`terraform output` возвращает `bastion_ip` и `alb_ip`, `yc vpc subnet list` - три подсети в зонах `ru-central1-a`, `ru-central1-d`, `ru-central1-e`, `yc vpc address list` - два резервных адреса. 
(на следующем скрине промежуточный `apply`, так как иза недоступности ip адресов извне пришлось несколько раз перераскатывать блок `infra` в этой части)
![](<Pasted image 20261129150810.png>)

![](<Pasted image 20261129150939.png>)

---

## 7. Модуль /compute: виртуальные машины и балансировщик

### 7.1 Что создаёт модуль (ресурсы ограничены квотой)

```
bastion          2 vCPU / 2 ГБ / 10 ГБ SSD, публичный адрес из infra
master           2 vCPU / 8 ГБ / 20 ГБ HDD, приватный
node-d, node-e   2 vCPU / 8 ГБ / 20 ГБ HDD, приватные
ALB              целевая группа из нод, два бэкенда с healthcheck,
                 HTTP-роутер, виртуальный хост, listener на 80
```

- Модуль зависит от `/infra`: сеть, подсети, группы безопасности и адреса приходят через `terraform_remote_state`. Обратной зависимости нет, поэтому цикла не возникает.

### 7.2 Выбор параметров ВМ

| Параметр            | Значение      | Почему                                                                 |
| ------------------- | ------------- | ---------------------------------------------------------------------- |
| платформа           | `standard-v3` | актуальная платформа, поддерживает `preemptible`                       |
| vCPU                | `2`           | хватает `control plane` и мониторингу на трёх нодах                    |
| доля CPU            | `50%`         | хватает для учебной нагрузки                                           |
| RAM                 | `8 ГБ`        | `Prometheus` и `Grafana` требуют памяти, `4 ГБ` мало, впритык          |
| диск `master` и нод | HDD `20 ГБ`   | квота SSD `10 ГБ` на зону, для образа Ubuntu с Kubernetes нужно больше |
| диск бастиона       | SSD `10 ГБ`   | бастиону нужен только `ssh` и `ansible`                                |
| `preemptible`       | `true`        | экономия для стенда                                                    |

Квоты описаны в главе 1. `preemptible` применяется ко всем четырём ВМ: флаг один, в переменной `preemptible`. Диски нод на HDD, потому что SSD-квота позволяет только `10 ГБ` на зону, а для образа Ubuntu с Kubernetes этого мало.

### 7.3 Содержимое файла `compute/variables.tf`

```hcl
variable "cloud_id" {
  type        = string
  default     = "b1g3g3a6ro9rr9hd0mvm"
  description = "Yandex Cloud ID"
}

variable "folder_id" {
  type        = string
  default     = "b1grsjmidldjs2rmkgd0"
  description = "Yandex Cloud Folder ID"
}

variable "default_zone" {
  type        = string
  default     = "ru-central1-a"
  description = "Availability zone"
}

variable "vm_platform" {
  type        = string
  default     = "standard-v3"
  description = "Compute platform"
}

variable "vm_cores" {
  type        = number
  default     = 2
  description = "vCPU per VM"
}

variable "vm_memory" {
  type        = number
  default     = 8
  description = "RAM per VM, GB"
}

variable "vm_core_fraction" {
  type        = number
  default     = 50
  description = "Guaranteed vCPU share, percent"
}

variable "disk_type" {
  type        = string
  default     = "network-hdd"
  description = "Boot disk type"
}

variable "disk_size" {
  type        = number
  default     = 20
  description = "Boot disk size, GB"
}

variable "preemptible" {
  type        = bool
  default     = true
  description = "Preemptible VMs, switch to false before the defense"
}

variable "ssh_public_key_path" {
  type        = string
  default     = "~/.ssh/id_ed25519.pub"
  description = "Public key added to the ansible user"
}

variable "ssh_private_key_path" {
  type        = string
  default     = "~/.ssh/id_k8s"
  description = "Private key for ansible and ssh"
}

variable "ansible_user" {
  type        = string
  default     = "ansible"
  description = "User for ansible and ssh"
}

variable "bastion_name" {
  type        = string
  default     = "final-project-bastion"
  description = "Bastion VM name and hostname"
}

# доступ к стейту infra через те же ключи, что в .backend.hcl
variable "state_bucket" {
  type        = string
  default     = "final-project-tfstate-b1g3g3a6ro9rr9hd0mvm"
  description = "Bucket with Terraform state"
}

variable "state_access_key" {
  type        = string
  sensitive   = true
  description = "Static key for the state bucket"
}

variable "state_secret_key" {
  type        = string
  sensitive   = true
  description = "Static secret for the state bucket"
}
```

##### Переменные делятся на три группы.

- Первая - параметры ВМ: платформа, ядра, память, доля CPU, тип и размер диска, `preemptible`. Они вынесены наружу, чтобы менять конфигурацию без правки ресурсов.
- Вторая - доступ: имя пользователя и пути к ключам. Значение `ssh_public_key_path` по умолчанию указывает на `~/.ssh/id_ed25519.pub`, а в `terraform.tfvars` переопределено на `~/.ssh/id_k8s.pub`, потому что ключ используется для `ansible` и `ssh` на бастион.
- Третья - доступ к состоянию `infra`: бакет и статические ключи. Это те же ключи, что в `.backend.hcl`, но передаются переменными, потому что `terraform_remote_state` читает бакет во время выполнения. Обе переменные помечены `sensitive`, поэтому Terraform не печатает их в выводе плана и `apply`.
### 7.4 Содержимое файла `compute/data.tf`

```hcl
locals {
  ssh_public_key = trimspace(file(pathexpand(var.ssh_public_key_path)))
}

data "terraform_remote_state" "infra" {
  backend = "s3"

  config = {
    bucket     = var.state_bucket
    key        = "infra/terraform.tfstate"
    region     = "ru-central1"
    access_key = var.state_access_key
    secret_key = var.state_secret_key

    endpoints = {
      s3 = "https://storage.yandexcloud.net"
    }

    skip_region_validation      = true
    skip_credentials_validation = true
    skip_requesting_account_id  = true
    skip_s3_checksum            = true
  }
}

data "yandex_compute_image" "ubuntu" {
  family = "ubuntu-2204-lts"
}
```

- `terraform_remote_state` читает состояние `infra` из того же бакета, но по другому ключу: `infra/terraform.tfstate` (не `compute/terraform.tfstate`).
- Публичный ключ читается из файла, путь к которому задан переменной,  `trimspace` убирает перевод строки в конце. Файл должен существовать до запуска `plan`, иначе `file()` завершится ошибкой; в CI workflow создаёт его отдельным шагом из `SSH_PUBLIC_KEY`.
- Образ берётся по семейству `ubuntu-2204-lts`. Terraform  выбирает актуальную сборку.

### 7.5 Содержимое файла `compute/instances.tf`

```hcl
# 1. Бастион 

resource "yandex_compute_instance" "bastion" {
  name        = var.bastion_name
  hostname    = var.bastion_name
  platform_id = "standard-v3"
  zone        = "ru-central1-a"

  resources {
    cores         = 2
    memory        = 2
    core_fraction = var.vm_core_fraction
  }

  boot_disk {
    initialize_params {
      image_id = data.yandex_compute_image.ubuntu.id
      type     = "network-ssd"
      size     = 10
    }
  }

  network_interface {
    subnet_id          = data.terraform_remote_state.infra.outputs.subnet_ids["ru-central1-a"]
    nat                = true
    nat_ip_address     = data.terraform_remote_state.infra.outputs.bastion_ip
    security_group_ids = [data.terraform_remote_state.infra.outputs.bastion_sg_id]
  }

  metadata = {
    ssh-keys  = "${var.ansible_user}:${local.ssh_public_key}"
    user-data = templatefile("${path.module}/cloud-init.yaml.tpl", { ssh_public_key = local.ssh_public_key, user = var.ansible_user })
  }

  scheduling_policy {
    preemptible = var.preemptible
  }

  # чтобы можно было менять метаданные (ключи, cloud-init) без пересоздания
  allow_stopping_for_update = true
}

# 2. Мастер 

resource "yandex_compute_instance" "master" {
  name        = "final-project-master"
  hostname    = "final-project-master"
  platform_id = var.vm_platform
  zone        = "ru-central1-a"

  resources {
    cores         = var.vm_cores
    memory        = var.vm_memory
    core_fraction = var.vm_core_fraction
  }

  boot_disk {
    initialize_params {
      image_id = data.yandex_compute_image.ubuntu.id
      type     = var.disk_type
      size     = var.disk_size
    }
  }

  network_interface {
    subnet_id          = data.terraform_remote_state.infra.outputs.subnet_ids["ru-central1-a"]
    nat                = false
    security_group_ids = [data.terraform_remote_state.infra.outputs.k8s_sg_id]
  }

  metadata = {
    ssh-keys  = "${var.ansible_user}:${local.ssh_public_key}"
    user-data = templatefile("${path.module}/cloud-init.yaml.tpl", { ssh_public_key = local.ssh_public_key, user = var.ansible_user })
  }

  scheduling_policy {
    preemptible = var.preemptible
  }

  allow_stopping_for_update = true
}

# 3. Ноды

resource "yandex_compute_instance" "node" {
  for_each = toset(["ru-central1-d", "ru-central1-e"])

  name        = "final-project-node-${substr(each.key, -1, 1)}"
  hostname    = "final-project-node-${substr(each.key, -1, 1)}"
  platform_id = var.vm_platform
  zone        = each.key

  resources {
    cores         = var.vm_cores
    memory        = var.vm_memory
    core_fraction = var.vm_core_fraction
  }

  boot_disk {
    initialize_params {
      image_id = data.yandex_compute_image.ubuntu.id
      type     = var.disk_type
      size     = var.disk_size
    }
  }

  network_interface {
    subnet_id          = data.terraform_remote_state.infra.outputs.subnet_ids[each.key]
    nat                = false
    security_group_ids = [data.terraform_remote_state.infra.outputs.k8s_sg_id]
  }

  metadata = {
    ssh-keys  = "${var.ansible_user}:${local.ssh_public_key}"
    user-data = templatefile("${path.module}/cloud-init.yaml.tpl", { ssh_public_key = local.ssh_public_key, user = var.ansible_user })
  }

  scheduling_policy {
    preemptible = var.preemptible
  }
}
```

Комментарии к решениям:

- **`for_each` по зонам для нод.** Две ноды различаются зоной, имена получаются из последней буквы зоны: `final-project-node-d`, `final-project-node-e`. Третья нода в существующей зоне добавляется одной строкой в список. Для новой зоны нужны ещё подсеть в `/infra` и запись в `allocation_policy` балансировщика.
- **Мастер отдельным ресурсом.** У него включён `allow_stopping_for_update`- метаданные можно менять без пересоздания. У нод его нет, изменение метаданных пересоздаёт ноду.
- **Платформа бастиона задана строкой, у остальных ВМ через переменную.** Бастион всегда `standard-v3` с фиксированными `2 vCPU` и `2 ГБ`; мастер и ноды должны меняться вместе с переменными.
- **`nat = false` у мастера и нод.** Публичных адресов у них нет, наружу они ходят через `NAT`-шлюз. Публичный адрес есть только у бастиона.

### 7.6 Содержимое файла `compute/cloud-init.yaml.tpl`

```yaml
#cloud-config
users:
  - name: ${user}
    groups: sudo
    shell: /bin/bash
    sudo: ["ALL=(ALL) NOPASSWD:ALL"]
    ssh_authorized_keys:
      - ${ssh_public_key}
```

- Шаблон подставляется в метаданные ВМ через `templatefile`, значения приходят из переменных `ansible_user` и `ssh_public_key_path`. `cloud-init` применяет его при первом запуске: создаёт пользователя `ansible`, добавляет его в группу `sudo`, кладёт публичный ключ в `authorized_keys`.
- `sudo: ["ALL=(ALL) NOPASSWD:ALL"]` нужен для `kubespray`: плейбук заходит по `ssh` и выполняет команды от `root` через `sudo` без запроса пароля. Отдельная ВМ для `ansible` не требуется.
- Публичный ключ приходит в шаблон уже без перевода строки, потому что в `data.tf` он читается через `trimspace`.

### 7.7 Содержимое файла `compute/alb.tf`

```hcl
# 1. Целевая группа

resource "yandex_alb_target_group" "nodes" {
  name = "final-project-nodes"

  dynamic "target" {
    for_each = yandex_compute_instance.node
    content {
      subnet_id  = data.terraform_remote_state.infra.outputs.subnet_ids[target.key]
      ip_address = target.value.network_interface[0].ip_address
    }
  }
}

# 2. Бэкенды

resource "yandex_alb_backend_group" "app" {
  name = "final-project-app"

  http_backend {
    name             = "app"
    weight           = 1
    port             = 30080
    target_group_ids = [yandex_alb_target_group.nodes.id]

    healthcheck {
      timeout             = "1s"
      interval            = "2s"
      healthy_threshold   = 2
      unhealthy_threshold = 2

      http_healthcheck {
        path = "/healthz"
      }
    }
  }
}

resource "yandex_alb_backend_group" "grafana" {
  name = "final-project-grafana"

  http_backend {
    name             = "grafana"
    weight           = 1
    port             = 30081
    target_group_ids = [yandex_alb_target_group.nodes.id]

    healthcheck {
      timeout             = "1s"
      interval            = "3s"
      healthy_threshold   = 2
      unhealthy_threshold = 2

      http_healthcheck {
        path = "/grafana/api/health"
      }
    }
  }
}

# 3. Маршрутизация

resource "yandex_alb_http_router" "this" {
  name = "final-project-router"
}

resource "yandex_alb_virtual_host" "this" {
  name           = "default"
  http_router_id = yandex_alb_http_router.this.id

  # сначала grafana, иначе её заберёт префикс /
  route {
    name = "grafana"

    http_route {
      http_match {
        path {
          prefix = "/grafana"
        }
      }

      http_route_action {
        backend_group_id = yandex_alb_backend_group.grafana.id
      }
    }
  }

  route {
    name = "app"

    http_route {
      http_match {
        path {
          prefix = "/"
        }
      }

      http_route_action {
        backend_group_id = yandex_alb_backend_group.app.id
      }
    }
  }
}

# 4. Балансировщик

resource "yandex_alb_load_balancer" "this" {
  name               = "final-project-alb"
  network_id         = data.terraform_remote_state.infra.outputs.network_id
  security_group_ids = [data.terraform_remote_state.infra.outputs.alb_sg_id]

  allocation_policy {
    dynamic "location" {
      for_each = ["ru-central1-a", "ru-central1-d", "ru-central1-e"]
      content {
        zone_id   = location.value
        subnet_id = data.terraform_remote_state.infra.outputs.subnet_ids[location.value]
      }
    }
  }

  listener {
    name = "http"

    endpoint {
      ports = [80]

      address {
        external_ipv4_address {
          address = data.terraform_remote_state.infra.outputs.alb_ip
        }
      }
    }

    http {
      handler {
        http_router_id = yandex_alb_http_router.this.id
      }
    }
  }
}
```

- Файл описывает четыре сущности: целевую группу из нод, два бэкенда с healthcheck, `HTTP`-роутер с виртуальным хостом и сам балансировщик со слушателем на `80`. 
### 7.8 Связь балансировщика и NodePort
   
   - Целевая группа собирается из нод, а не из подов. Для каждой ноды берётся её приватный адрес из результата создания ВМ и идентификатор подсети из состояния `/infra`. Бэкенды указывают порты `30080` и `30081`, это `NodePort` сервисов приложения и Grafana.
   
   Цепочка получается такой:
   
   ```
   пользователь -> ALB:80 -> нода:30080 -> kube-proxy -> под приложения
                        -> нода:30081 -> kube-proxy -> под Grafana
   ```
   
  - Балансировать поды напрямую нельзя: `ALB` работает с IP-адресами, а не с подами. `NodePort` при этом единственный стабильный адрес на ноде: поды переезжают, а нода остаётся.
   
   - Healthcheck проверяет приложение, а не порт. Для приложения это `/healthz`, его отдаёт `nginx`. Для Grafana `/grafana/api/health`, потому что она опубликована на подпути. Интервал `2s` у приложения и `3s` у Grafana означает легкую нагрузку Grafana для экономии ресурсов (дефицит по квоте).

### 7.9 Маршруты

В виртуальном хосте маршрут `/grafana` объявлен до маршрута `/`. Если сделать наоборот, префикс `/` перехватит всё, и Grafana станет недоступна: `ALB` выбирает первое подходящее правило. 

### 7.10 Содержимое файла `compute/outputs.tf`

```hcl
output "bastion_ip" {
  value = data.terraform_remote_state.infra.outputs.bastion_ip
}

output "alb_ip" {
  value = data.terraform_remote_state.infra.outputs.alb_ip
}

output "alb_router_id" {
  value = yandex_alb_http_router.this.id
}

output "master_ip" {
  value = yandex_compute_instance.master.network_interface[0].ip_address
}

output "node_ips" {
  value = {
    node-d = yandex_compute_instance.node["ru-central1-d"].network_interface[0].ip_address
    node-e = yandex_compute_instance.node["ru-central1-e"].network_interface[0].ip_address
  }
}

output "ansible_user" {
  value = var.ansible_user
}

output "ssh_private_key_path" {
  value = var.ssh_private_key_path
}

output "ssh_config" {
  value = templatefile("${path.module}/ssh_config.tpl", {
    bastion_ip           = data.terraform_remote_state.infra.outputs.bastion_ip
    ansible_user         = var.ansible_user
    ssh_private_key_path = var.ssh_private_key_path
  })
}
```

##### Outputs делятся на три группы 
- Первая - адреса: `bastion_ip` и `alb_ip` берутся из `infra`, `master_ip` и `node_ips` - из созданных ВМ. 
- Вторая - служебные значения для `run.sh`: `ansible_user` и `ssh_private_key_path`. 
- Третья - `ssh_config`: готовый текст конфигурации `ssh`, собранный из шаблона.

`ssh_config` нужен, чтобы `run.sh generate` записал файл `compute/ansible/ssh_config` и дальше можно было ходить на ноды через бастион одной командой, без ручного набора ключей и адресов.
### 7.11 При применении:

Сборка файла `.backend.hcl` и `terraform.tfvars`:

```bash
cd /srv/projects/final_project/final_project/compute

cat > .backend.hcl <<EOF
bucket     = "$(terraform -chdir=../bootstrap output -raw bucket)"
key        = "compute/terraform.tfstate"
region     = "ru-central1"
access_key = "$(terraform -chdir=../bootstrap output -raw access_key)"
secret_key = "$(terraform -chdir=../bootstrap output -raw secret_key)"

endpoints = {
  s3 = "https://storage.yandexcloud.net"
}

skip_region_validation      = true
skip_credentials_validation = true
skip_requesting_account_id  = true
skip_s3_checksum            = true
EOF

cat > terraform.tfvars <<EOF
cloud_id            = "b1g3g3a6ro9rr9hd0mvm"
folder_id           = "b1grsjmidldjs2rmkgd0"
state_access_key    = "$(terraform -chdir=../bootstrap output -raw access_key)"
state_secret_key    = "$(terraform -chdir=../bootstrap output -raw secret_key)"
ssh_public_key_path = "~/.ssh/id_k8s.pub"
EOF


terraform init -backend-config=.backend.hcl
terraform plan
terraform apply
```

![](<Pasted image 20261129002026.png>)

![](<Pasted image 20261129151015.png>)

![](<Pasted image 20261129003105.png>)

![](<Pasted image 20261129003141.png>)

`terraform apply` каталоге `/compute` создал 10 ресурсов:

```
ВМ бастиона                 1
ВМ мастера                  1
ВМ нод                     2
целевая группа              1
бэкенды                    2
роутер                     1
виртуальный хост            1
балансировщик               1
```

- Виртуальный хост - это сущность внутри HTTP-роутера ALB. Он группирует правила маршрутизации для набора доменов. В текуще архитектуре хост один и называется `default`. Он принимает запросы к любому домену, потому что собственного домена у стенда нет. Обращение идёт по IP-адресу. Внутри него задан порядок маршрутов, где `/grafana` идёт перед `/`. Если бы доменов было несколько, на каждый нужен был бы свой виртуальный хост с правилами и, при необходимости, своим сертификатом.

##### Проверка:

```bash
yc compute instance list
yc alb load-balancer list
yc alb target-group list
```

![](<Pasted image 20261129003249.png>)

---
## Часть II. Кластер

## 8. Установка Kubernetes через kubespray

### 8.1 Версии

```
kubespray      v2.28.0
Kubernetes     1.31.4
CNI            Calico
ansible        9.13.0, core 2.16.20
control plane  1 (master)
рабочие ноды   2 (node-d, node-e)
```

Версия Kubernetes задана в `group_vars/k8s_cluster/k8s-cluster.yml`, версия kubespray - переменной `KUBESPRAY_VERSION` в `run.sh`, ansible ставится из `requirements.txt` kubespray в отдельный `venv`. Версии зафиксированы, чтобы раскатка через месяц не принесла другой Kubernetes.

### 8.2 Состав каталога `compute/ansible/`

```
compute/ansible/
  run.sh                     обёртка: генерация инвентаря, установка, kubeconfig, туннель
  inventory.yml.tpl          шаблон инвентаря
  group_vars/k8s_cluster/    переопределения поверх дефолтов kubespray
  inventory.yml              генерируется, в git не попадает
  ssh_config                 генерируется, в git не попадает
```

В репозитории скрипт, шаблон инвентаря и `group_vars`. Файлы `inventory.yml` и `ssh_config` собираются из выходных значений Terraform и добавлены в `.gitignore`, поэтому адреса в них не хранятся. После пересоздания ВМ надо заново выполнить `run.sh generate`.

Шаблон `ssh_config` находится в `compute/ssh_config.tpl`, а не в каталоге `ansible`.Он относится к модулю `compute` и рендерится в выход `ssh_config`, откуда его забирает `run.sh`.

Кubespray и его `venv` лежат вне репозитория, в `/srv/projects/kubespray`.

### 8.3 Содержимое файла `compute/ansible/run.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail

SCRIPT_DIR=$(cd "$(dirname "$0")" && pwd)
TF_DIR=$(cd "$SCRIPT_DIR/.." && pwd)

INVENTORY="$SCRIPT_DIR/inventory.yml"
SSH_CONFIG="$SCRIPT_DIR/ssh_config"

KUBESPRAY_DIR=${KUBESPRAY_DIR:-/srv/projects/kubespray}
KUBESPRAY_VERSION=${KUBESPRAY_VERSION:-v2.28.0}

usage() {
  cat <<EOF
usage: $0 {generate|uptime|cluster|kubeconfig|tunnel}

  generate    собрать inventory.yml и ssh_config из terraform output
  uptime      показать команду проверки доступа к мастеру
  cluster     установить кластер через kubespray
  kubeconfig  забрать admin.conf с мастера в ~/.kube/config-final-project
  tunnel      держать туннель к API на 127.0.0.1:6443
EOF
}

require_ssh_config() {
  if [ ! -f "$SSH_CONFIG" ]; then
    echo "нет $SSH_CONFIG, сначала: $0 generate" >&2
    exit 1
  fi
}

cmd_generate() {
  local json
  json=$(terraform -chdir="$TF_DIR" output -json)

  JSON="$json" python3 - "$SCRIPT_DIR" <<'PY'
import json
import os
import sys
from string import Template

data = json.loads(os.environ["JSON"])
script_dir = sys.argv[1]


def value(name):
    return data[name]["value"]


nodes = value("node_ips")
mapping = {
    "ansible_user": value("ansible_user"),
    "ssh_private_key_path": os.path.expanduser(value("ssh_private_key_path")),
    "bastion_ip": value("bastion_ip"),
    "master_ip": value("master_ip"),
    "node_d_ip": nodes["node-d"],
    "node_e_ip": nodes["node-e"],
}

with open(os.path.join(script_dir, "inventory.yml.tpl")) as template_file:
    template = Template(template_file.read())

with open(os.path.join(script_dir, "inventory.yml"), "w") as inventory_file:
    inventory_file.write(template.substitute(mapping))
PY

  terraform -chdir="$TF_DIR" output -raw ssh_config > "$SSH_CONFIG"
  chmod 600 "$SSH_CONFIG"

  echo "сгенерировано:"
  echo "  $INVENTORY"
  echo "  $SSH_CONFIG"
}

cmd_uptime() {
  require_ssh_config
  local master_ip
  master_ip=$(terraform -chdir="$TF_DIR" output -raw master_ip)
  echo "ssh -F $SSH_CONFIG $master_ip"
}

cmd_cluster() {
  require_ssh_config
  if [ ! -f "$INVENTORY" ]; then
    echo "нет $INVENTORY, сначала: $0 generate" >&2
    exit 1
  fi

  if [ ! -d "$KUBESPRAY_DIR/.git" ]; then
    git clone --branch "$KUBESPRAY_VERSION" --depth 1 \
      https://github.com/kubernetes-sigs/kubespray.git "$KUBESPRAY_DIR"
  fi

  cd "$KUBESPRAY_DIR"

  if [ ! -f .venv/bin/activate ]; then
    rm -rf .venv
    python3 -m venv .venv
  fi
  # shellcheck disable=SC1091
  source .venv/bin/activate
  pip install -q -r requirements.txt

  ansible-playbook -i "$INVENTORY" --become --become-user=root cluster.yml
}

cmd_kubeconfig() {
  require_ssh_config
  local master_ip target
  master_ip=$(terraform -chdir="$TF_DIR" output -raw master_ip)
  target="$HOME/.kube/config-final-project"

  mkdir -p "$(dirname "$target")"
  ssh -F "$SSH_CONFIG" "$master_ip" 'sudo cat /etc/kubernetes/admin.conf' > "$target"
 
  # мастер приватный, API через туннель
  sed -i 's#server: https://.*:6443#server: https://127.0.0.1:6443#' "$target"
  chmod 600 "$target"

  echo "KUBECONFIG=$target"
  echo "в одном терминале: bash $0 tunnel"
  echo "в другом: export KUBECONFIG=$target"
}

cmd_tunnel() {
  require_ssh_config
  local master_ip
  master_ip=$(terraform -chdir="$TF_DIR" output -raw master_ip)
  echo "туннель https://127.0.0.1:6443 → $master_ip (Ctrl+C для выхода)"
  exec ssh -F "$SSH_CONFIG" -N -L 6443:"$master_ip":6443 "$master_ip"
}

case "${1:-}" in
  generate) cmd_generate ;;
  uptime) cmd_uptime ;;
  cluster) cmd_cluster ;;
  kubeconfig) cmd_kubeconfig ;;
  tunnel) cmd_tunnel ;;
  *) usage; exit 1 ;;
esac
```

##### Схема с генерацией инвентаря из выходов Terraform повторяет штатный подход kubespray и используется в публичных реализациях для Yandex Cloud. Подобные реализации и замысел описан тут:
https://github.com/kubernetes-sigs/kubespray/blob/master/contrib/terraform/terraform.py
https://github.com/patsevanton/kubespray_terraform_yandex_cloud
https://github.com/kubernetes-sigs/kubespray/tree/master/contrib/terraform
https://github.com/nikolay480/devops-diplom-yandexcloud
https://deepwiki.com/varuzhnikov/proxmox-lvm-k8s-cluster-hetzner-terraform-kubespray/3.2-configuration-artifact-generation
https://medium.com/@0x01a/kubernetes-on-opennebula-the-vcenter-way-bringing-terraform-provisioning-to-kubespray-3ccd360d1aea

- **`generate` читает `terraform output -json`.** Инвентарь и `ssh_config` собираются из состояния Terraform, поэтому после пересоздания ВМ надо повторить команду.
- **`require_ssh_config` вызывается до остальных команд.** Без `ssh_config` - `kubeconfig`, `tunnel` и `cluster` работать не могут.
- **`set -euo pipefail`.** Если падает `terraform output` или `pip install`, скрипт останавливается, а не продолжает с пустым инвентарём.
- **Проверка `venv` по файлу `activate`, а не по каталогу.** Каталог `.venv` мог остаться частично созданным.
- - **`chmod 600` на `ssh_config`.** В файле адрес бастиона, имя пользователя и путь к приватному ключу, а не сам ключ. Права `600` оставляют чтение и запись владельцу. Это сделано для страховки, а ключ лежит отдельно, в `~/.ssh/id_k8s`.
- **`cluster` можно запускать повторно.** `kubespray` идемпотентен. Если плейбук прервался на середине, повторный запуск продолжает с текущего состояния, а не начинает заново.
- **`kubeconfig` подменяет адрес API на `127.0.0.1`.** Мастер приватный, поэтому `kubectl` с рабочей машины ходит через `ssh`-туннель. Команда `tunnel` держит этот туннель, а в постоянной эксплуатации она обёрнута в службу `kube-tunnel`.
- **Вывод `kubeconfig` подсказывает временный вариант.** Строка `export KUBECONFIG=...` нужна, если не хочется делать симлинк `~/.kube/config`. В отчёте используется симлинк, он описан в разделе 8.7.

### 8.4 Содержимое файла шаблона инвентаря `inventory.yml.tpl`

```yaml
all:
  vars:
    ansible_user: ${ansible_user}
    ansible_ssh_private_key_file: ${ssh_private_key_path}
    ansible_ssh_common_args: >-
      -o StrictHostKeyChecking=no
      -o UserKnownHostsFile=/dev/null
      -o ControlMaster=no
      -o ControlPath=none
      -o ServerAliveInterval=30
      -o ServerAliveCountMax=3
      -o ConnectTimeout=30
      -o ProxyCommand="ssh -i ${ssh_private_key_path} -W %h:%p ${ansible_user}@${bastion_ip}"
  hosts:
    master:
      ansible_host: ${master_ip}
    node-d:
      ansible_host: ${node_d_ip}
    node-e:
      ansible_host: ${node_e_ip}
  children:
    kube_control_plane:
      hosts:
        master:
    kube_node:
      hosts:
        node-d:
        node-e:
    etcd:
      hosts:
        master:
    k8s_cluster:
      children:
        kube_control_plane:
        kube_node:
```

Разбор:

- **`ProxyCommand` через бастион.** Узлы приватные, напрямую к ним не подключиться. `ssh` сначала открывает соединение с бастионом, дальше `-W %h:%p` пробрасывает поток к целевому хосту. Ключ и адрес бастиона подставляются из `outputs` Terraform.
- **`ControlMaster=no` и `ControlPath=none`.** Без этого `ssh` переиспользует общее соединение, и после разрыва оно остаётся открытым: `ansible` ждёт ответа и висит. Отключение мультиплексирования убрало зависания.
- **Keepalive `ServerAliveInterval=30`.** Задачи `kubespray` идут долго, соединение без keepalive успевало умереть.
- **`ConnectTimeout=30`.** Если бастион недоступен, задача падает через 30 секунд, а не ждёт таймаута по умолчанию.
- **Группы `kube_control_plane`, `kube_node`, `etcd`.** Это инструкция `kubespray`. По этим группам он понимает, где ставить `control plane`, где рабочие ноды, где `etcd`. Одна нода совмещает роли мастера и `etcd`, для учебного стенда этого достаточно, в продакшне нет..
- **`k8s_cluster` собирает обе группы.** Плейбуки обращаются к общей группе `k8s_cluster`, когда действие нужно на всех узлах.

### 8.5 Содержимое файла `ssh_config`

Файл генерируется из шаблона `compute/ssh_config.tpl` и попадает в `compute/ansible/ssh_config`. Он нужен, чтобы ходить на приватные узлы через бастион.

```text
Host bastion
    HostName ${bastion_ip}
    User ${ansible_user}
    IdentityFile ${ssh_private_key_path}
    IdentitiesOnly yes
    StrictHostKeyChecking accept-new
    UserKnownHostsFile /dev/null
    ServerAliveInterval 30
    ServerAliveCountMax 3
    ConnectTimeout 30

Host 10.10.*
    User ${ansible_user}
    IdentityFile ${ssh_private_key_path}
    IdentitiesOnly yes
    ProxyJump bastion
    StrictHostKeyChecking accept-new
    UserKnownHostsFile /dev/null
    ServerAliveInterval 30
    ServerAliveCountMax 3
    ConnectTimeout 30
```

Разбор:

- **`Host bastion`** - псевдоним для бастиона. `HostName` подставляется из выхода Terraform, поэтому адрес в файле не хардкодится.
- **`Host 10.10.*`** - правило для всех приватных адресов сети. Одного блока достаточно, чтобы любой узел в подсетях открывался через бастион.
- **`ProxyJump bastion`** - `ssh` сначала подключается к бастиону, а уже оттуда к целевому хосту. Это замена ручному `ssh -o ProxyCommand=...`.
- **`IdentitiesOnly yes`** - использовать только указанный ключ. Без этого `ssh` мог предъявить не тот ключ и получить отказ.
- **`StrictHostKeyChecking accept-new` и `UserKnownHostsFile /dev/null`** - при пересоздании ВМ меняются ключи хостов, без этих опций `ssh` отказывался подключаться к известному хосту с новым ключом. Для учебного стенда норм, в продакшене лучше вести `known_hosts`.
- **`ServerAliveInterval` и `ServerAliveCountMax`** - keepalive. Долгие задачи `ansible` идут без вывода, и без keepalive соединение умирает.
- **`ConnectTimeout 30`** - если бастион недоступен, `ssh` падает за 30 секунд, а не висит.

Использование:

```bash
ssh -F compute/ansible/ssh_config 10.10.1.10        # мастер
ssh -F compute/ansible/ssh_config 10.10.3.29        # node-d
scp -F compute/ansible/ssh_config file 10.10.2.24:  # копирование на node-e
```

Файл создаёт `run.sh generate`, а используют его `run.sh kubeconfig` и `run.sh tunnel`: оба передают `-F $SSH_CONFIG`, поэтому ключ и прыжок через бастион не дублируются в коде.
### 8.6 Содержимое файла `group_vars/k8s_cluster/k8s-cluster.yml`

Это файл переменных, который переопределяет значения по умолчанию из самого kubespray.
   
   ```yaml
   ---   
   kube_version: 1.31.4
   kube_network_plugin: calico
   
   # kubeconfig забираю на рабочую машину
   kubeconfig_localhost: true
   
   # внешний адрес мастера попадает в SAN сертификата API. адрес мастера берётся из инвентаря без хардкода
   supplementary_addresses_in_ssl_keys:
     - "{{ hostvars['master'].ansible_host }}"
   
   controlPlaneEndpoint: "{{ hostvars['master'].ansible_host }}:6443"
   ```

##### Ansible читает group_vars из каталога инвентаря и применяет их к группе k8s_cluster после дефолтов ролей, поэтому значения применяются. Каталог назван по группе: всё, что в нём лежит, действует на хосты группы `k8s_cluster`- мастер и ноды. Cами файлы kubespray остаются чистыми, обновление kubespray не конфликтует с настройками.

   - **`kube_version` без префикса `v`.** С `v1.31.4` плейбук падает на проверке версии. `kubespray` ждёт числовой формат. Это была одна из первых ошибок при установке.
   - **`kubeconfig_localhost: true`.** `kubespray` сохраняет копию `admin.conf` в каталоге `artifacts` рядом с плейбуком. `run.sh kubeconfig` этот файл не использует: он забирает `/etc/kubernetes/admin.conf` с мастера по `ssh` и подменяет в нём адрес API на `127.0.0.1`, чтобы работать через туннель.
   - **`supplementary_addresses_in_ssl_keys`.** Адрес мастера добавляется в `SAN` сертификата API. Без этого `kubectl` с бастиона или через туннель получил бы ошибку проверки сертификата.
   - **`controlPlaneEndpoint`.** Задаёт адрес API для `kubeadm`, по нему настраивается `control plane` и проверяется доступность мастера.
### 8.7 Порядок установки и доступ к кластеру

```bash
cd /srv/projects/final_project/final_project/compute/ansible

bash run.sh generate    # inventory.yml и ssh_config из terraform output
bash run.sh uptime      # проверка, что ssh до мастера работает
bash run.sh cluster     # установка, 20-40 минут
bash run.sh kubeconfig  # admin.conf в ~/.kube/config-final-project
```

![](<Pasted image 20261129162658.png>)

После этого `kubectl` нужен туннель, потому что API приватный. Он оформлен как пользовательская служба `systemd`:

```bash
mkdir -p ~/.config/systemd/user
cat > ~/.config/systemd/user/kube-tunnel.service <<EOF
[Unit]
Description=SSH tunnel to Kubernetes API

[Service]
ExecStart=/srv/projects/final_project/final_project/compute/ansible/run.sh tunnel
Restart=always
RestartSec=5

[Install]
WantedBy=default.target
EOF

systemctl --user daemon-reload
systemctl --user enable --now kube-tunnel
systemctl --user status kube-tunnel --no-pager
loginctl enable-linger artur
```

![](<Pasted image 20261129162808.png>)

`loginctl enable-linger` нужен, чтобы служба работала без активной сессии: иначе `systemd` останавливает пользовательские юниты при выходе из системы.

Симлинк делает конфиг конфигом по умолчанию:

```bash
ln -sfn ~/.kube/config-final-project ~/.kube/config
kubectl get nodes
```

![](<Pasted image 20261129162848.png>)

После пересоздания `compute` адрес мастера меняется, поэтому оба шага повторяются: `bash run.sh kubeconfig`, затем `systemctl --user restart kube-tunnel`. Без этого `kubectl` будет ходить в старый туннель.

### 8.8 Проблемы, с которыми столкнулся и пришлось решать

- **`kube_version: v1.31.4`.** Первый запуск упал на проверке версии: `kubespray` ожидает числовой формат без префикса `v`. Лечение: `kube_version: 1.31.4` в `group_vars`.

- **Зависание плейбука на середине.** `ansible` открывал `ssh`-соединения через бастион, соединения умирали, и задачи висели без вывода. Лечение: keepalive (`ServerAliveInterval`, `ServerAliveCountMax`) и отключение мультиплексирования. `ControlMaster=no` и `ControlPath=none` каждый вызов ssh открывает новое соединение. Это немного медленнее и больше одновременных сессий на бастионе. Но когда управляющее соединение умирает, ansible не ждёт по нему ответ, а получает ошибку сразу и переподключается. В отладке это убрало зависания плейбука.

- **`unreachable=1` на CoreDNS.** Первый прогон прервался на шаге с `CoreDNS`, повторный запуск дошёл до конца с `failed=0`. Точная причина не установлена, вероятнее всего кратковременный обрыв соединения, по "внешним причинам". Вообще, "внешние причины", обрывы, недоступность протоколов и IP адресов были постоянно и увеличили кратно время на выполнение задания. Повторный запуск безопасен: `kubespray` идемпотентен и продолжает с текущего состояния.

- **Неполный `venv`.** Один раз каталог `.venv` создался без `pip`, и установка зависимостей падала. Лечение: проверка по `.venv/bin/activate` вместо проверки каталога и пересоздание `venv` с нуля.

- Постоянные сетевые обрывы и отвалы, прерывания скачивания. Нужные пакеты скачивались несколько часов вместо 30 минут. Доступные ip адреса перебирал на стороне облака порядка 30 раз. Основная проблема - ограничения регулятора. Поддержка не признает проблем на своей стороне. 

### 8.9 Проверка связности

Выполняется сразу после установки кластера. Сеть и `ssh` к этому моменту уже работают, а API начинает слушать `6443`.

```bash

export PROJECT=/srv/projects/final_project/final_project
export SSH_CONFIG=$PROJECT/compute/ansible/ssh_config
export BASTION_IP=$(terraform -chdir=$PROJECT/compute output -raw bastion_ip)
export MASTER_IP=$(terraform -chdir=$PROJECT/compute output -raw master_ip)
export NODE_D_IP=$(terraform -chdir=$PROJECT/compute output -json node_ips | jq -r '."node-d"')

# ssh на узлы через бастион
ssh -F $SSH_CONFIG $MASTER_IP "hostname"
ssh -F $SSH_CONFIG $NODE_D_IP "hostname"

# исходящий трафик через NAT-шлюз
ssh -F $SSH_CONFIG $MASTER_IP "curl -s -o /dev/null -w '%{http_code}\n' https://github.com"

# API слушает: проверка с бастиона, а не с рабочей машины
ssh -i ~/.ssh/id_k8s ansible@$BASTION_IP "nc -z -w 3 $MASTER_IP 6443; echo код: \$?"
```

![](<Pasted image 20261129165830.png>)

![](<Pasted image 20261129165830 1.png>)

Имена `master` и `node-d`, `200` от `github.com`, `код: 0` от проверки `6443`. Проверка порта с рабочей машины невозможна: адрес мастера приватный.

### 8.10 Проверки после установки

Первая проверка API и узлов после установки. Проверки ssh и исходящего трафика выполнялись раньше, в разделе 7.12, когда кластера ещё не было.

```bash
kubectl get nodes -o wide
kubectl get pods -A
kubectl -n kube-system get pods
kubectl cluster-info
```

![](<Pasted image 20261129170107.png>)

Три ноды в состоянии `Ready` с версией `v1.31.4`, все поды в `kube-system` в `Running`, `cluster-info` показывает адрес API `https://127.0.0.1:6443`. 

---
## Часть III. Приложение и мониторинг

## 9. Тестовое приложение и его образ

### 9.1 Отдельный репозиторий

Приложение вынесено в самостоятельный репозиторий `final-project-app`. Инфраструктурный репозиторий меняется редко и требует доступа к облаку, приложение меняется часто и собирается автоматически. У них разные жизненные циклы, поэтому и репозитории разные.

В сборке участвуют четыре файла:

```
Dockerfile        многоступенчатая сборка
nginx.conf        конфигурация сервера
index.html        статическая страница с подстановкой версии
.dockerignore     что не тащить в контекст сборки
```

Кроме них в репозитории есть workflow сборки и `.gitignore`.

### 9.2 Содержимое файла `app/Dockerfile` в самостоятельном репозитории (https://github.com/ArturP1rozhkov/final-project-app)

```dockerfile

# версия и дата подставляются в страницу на сборке
FROM alpine:3.20 AS build

ARG APP_VERSION=dev
ARG BUILD_DATE=unknown

WORKDIR /src
COPY index.html .
RUN sed -e "s/__VERSION__/${APP_VERSION}/g" \
        -e "s/__DATE__/${BUILD_DATE}/g" \
        index.html > /index.html

FROM nginx:1.27-alpine

COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /index.html /usr/share/nginx/html/index.html

EXPOSE 8080
```

https://docs.docker.com/reference/dockerfile/
https://docs.docker.com/build/building/multi-stage/
https://docs.docker.com/reference/dockerfile/#understand-how-arg-and-from-interact
https://hub.docker.com/_/nginx
https://code.overheid.nl/MinBZK/invulhulpen/raw/tag/v2026.8.24/containers/frontend/overlay.Dockerfile - пример

Почему сборка двухступенчатая:

- **В финальный образ не попадают инструменты сборки.** `sed` и исходный `index.html` остаются в первом слое. В итоговом образе только `nginx` и готовый `html`, в регистри он занимает около `20 МБ` в сжатом виде.
- **Версия и дата подставляются на этапе сборки.** `ARG` приходят из CI: `APP_VERSION` - тег или `sha-<коммит>`, `BUILD_DATE` - дата сборки. Страница показывает, какой именно образ сейчас работает.
- **Порт `8080`.** Выбран, чтобы контейнеру не требовался привилегированный порт `80`. Контейнер при этом запускается от `root`, потому что образ `nginx` по умолчанию такой. Для запуска от непривилегированного пользователя нужна отдельная настройка образа.
- **`EXPOSE 8080`.** Только документация порта, на публикацию он не влияет: наружу сервис выходит через `NodePort`.

Сборка проверяется локально, до пуша в реестр. Команды выполняются на рабочей машине в каталоге `app`:

```bash
cd /srv/projects/final_project/app
docker build --build-arg APP_VERSION=v1 --build-arg BUILD_DATE="$(date -u +%F)" -t app:test .
docker run --rm -d --name app-test -p 18080:8080 app:test
curl -s http://127.0.0.1:8080/ | grep -i версия
docker stop app-test
```

Порт `8080` на рабочей машине занят другим контейнером, поэтому для проверки используется `18080`. Внутри контейнера приложение слушает `8080`.

![](<Pasted image 20261129173005.png>)

### 9.3 Содержимое файла `nginx.conf` в самостоятельном репозитории (https://github.com/ArturP1rozhkov/final-project-app)

```nginx
server {
    listen 8080;
    server_name _;

    root /usr/share/nginx/html;
    index index.html;

    location = /healthz {
        access_log off;
        add_header Content-Type text/plain;
        return 200 "ok\n";
    }

    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

- **`server_name _`.** Сервер принимает запросы к любому имени хоста. Домена у стенда нет, обращение идёт по IP-адресу балансировщика, поэтому привязываться к конкретному имени не надо.
- **`/healthz` отдаёт `200` без доступа к диску.** Этот путь проверяет healthcheck балансировщика и `readiness`-проба Kubernetes. 
- **`access_log off` только для healthcheck.** Иначе лог заполняется проверками каждые две секунды, а остальные запросы продолжают логироваться.
- **`try_files $uri $uri/ /index.html`.** Для несуществующего пути отдаётся главная страница, а не `404`.

### 9.4 Содержимое файла `index.html` в том же репозитории приложения

```html
<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="utf-8">
  <title>final-project</title>
  <style>
    body { font-family: system-ui, sans-serif; margin: 4rem auto; max-width: 40rem; }
    code { background: #f2f2f2; padding: .1rem .3rem; }
  </style>
</head>
<body>
  <h1>final-project</h1>
  <p>Стенд Netology: Yandex Cloud, kubespray, kube-prometheus-stack.</p>
  <p>Версия сборки: <strong>__VERSION__</strong></p>
  <p>Дата сборки: __DATE__</p>
  <p>Проверка живости: <code>/healthz</code></p>
</body>
</html>
```

Плейсхолдеры `__VERSION__` и `__DATE__` заменяются на этапе сборки. Это позволяет проверять деплой визуально: после тега `v1.0.0` на странице должна быть именно эта версия, а не `latest`.

Если собрать образ без `--build-arg`, в `ARG` действуют значения по умолчанию `dev` и `unknown`, и на странице будет `dev`. В CI аргументы передаются всегда, поэтому рабочий стенд показывает тег или `sha-<коммит>`.

### 9.5 Содержимое файла `.dockerignore` в том же репозитории приложения:
   
   ```text
   # app/.dockerignore
   
   .git
   .github
   
   ```
   
   `.dockerignore` уменьшает контекст сборки. Демону не отправляются `.git` и каталог workflow, история репозитория и документация. В образ эти файлы не попадают в любом случае, потому что `COPY` копирует только `index.html` и `nginx.conf`.

### 9.6 Сборка и публикация образа

Сборка выполняется вручную один раз, чтобы проверить `Dockerfile` и получить первый образ. Дальше то же самое делает workflow приложения.

Идентификатор реестра берётся из вывода Terraform и подставляется в команды:

```bash
cd /srv/projects/final_project/final_project
export REG=$(terraform -chdir=infra output -raw registry_id)
echo "$REG"
```

![](<Pasted image 20261129174743.png>)

```bash
cd /srv/projects/final_project/app

docker login --username json_key --password-stdin cr.yandex < ~/.yc/authorized_key.json

docker build \
  --build-arg APP_VERSION=v1 \
  --build-arg BUILD_DATE="$(date -u +%F)" \
  -t cr.yandex/$REG/final-project-app:v1 \
  -t cr.yandex/$REG/final-project-app:latest .

docker push cr.yandex/$REG/final-project-app:v1
docker push cr.yandex/$REG/final-project-app:latest
```

Проверка:

```bash
yc container image list --repository-name $REG/final-project-app
```

![](<Pasted image 20261129182100.png>)

В `k8s/app/deployment.yaml` идентификатор реестра не хранится: в образе стоит `cr.yandex/${REG}/final-project-app:latest`, а `REG` подставляется при применении манифеста командой `envsubst` (раздел 10.4). Поэтому при пересоздании `infra` манифест править не нужно.
   
   `kubectl set image` нужен для другого: он меняет тег уже развёрнутого приложения. Этой командой пользуется CD при деплое по тегу:
   
```bash
   kubectl -n app set image deploy/app app=cr.yandex/$REG/final-project-app:$TAG
   kubectl -n app rollout status deploy/app --timeout=180s
```

---
## 10. Манифесты Kubernetes для приложения

### 10.1 Пространства имён и уровни безопасности. Содержимое файла `k8s/namespaces.yaml`

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: app
  labels:
    pod-security.kubernetes.io/enforce: baseline
    pod-security.kubernetes.io/warn: restricted
---
apiVersion: v1
kind: Namespace
metadata:
  name: monitoring
  labels:
    pod-security.kubernetes.io/enforce: privileged
```

Два пространства имён разделяют приложение и мониторинг, и у каждого свой уровень `Pod Security Admission`.

- **`app`** - режим `baseline`, предупреждения по `restricted`. Приложению не нужны привилегии, поэтому строгий режим не мешает и предупреждает, если кто-то попробует запустить под с расширенными правами.
- **`monitoring`** - режим `privileged`. `node-exporter` использует `hostNetwork` и `hostPort`, а `baseline` такие поля запрещает. Кроме того, оператору и `kube-state-metrics` нужны широкие права на объекты кластера. В строгом режиме чарт не установится.

### 10.2 Содержимое файла `k8s/app/deployment.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app
  namespace: app
  labels:
    app.kubernetes.io/name: app
spec:
  replicas: 2
  selector:
    matchLabels:
      app.kubernetes.io/name: app
  template:
    metadata:
      labels:
        app.kubernetes.io/name: app
    spec:
      imagePullSecrets:
        - name: yc-registry
      containers:
        - name: app
          image: cr.yandex/${REG}/final-project-app:latest
          imagePullPolicy: Always
          ports:
            - name: http
              containerPort: 8080
          readinessProbe:
            httpGet:
              path: /healthz
              port: http
            initialDelaySeconds: 3
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /healthz
              port: http
            initialDelaySeconds: 10
            periodSeconds: 10
          resources:
            requests:
              cpu: 50m
              memory: 64Mi
            limits:
              cpu: 200m
              memory: 128Mi
```

Решения:

- **Две реплики.** Достаточно для учебного проекта, проверки распределения трафика и переезда пода при необходимости.
- **`imagePullSecrets: yc-registry`.** Реестр приватный, под не может скачать образ анонимно. Секрет создаётся командой `kubectl create secret docker-registry` и содержит ключ сервисного аккаунта.
- **Раздельные `readiness` и `liveness`.** `readiness` убирает под из эндпоинтов сервиса, если приложение перестало отвечать, но не убивает контейнер. `liveness` перезапускает контейнер, если он завис. Задержки разные: `readiness` проверяет через 3 секунды, `liveness` через 10, чтобы контейнер не перезапускали в момент старта.
- **`requests` и `limits`.** `requests` определяет, сколько ресурсов планировщик гарантирует поду, `limits` - сколько максимум разрешено. Для статики хватает `64Mi` запроса и `128Mi` лимита.
- **`imagePullPolicy: Always`.** С тегом `latest` Kubernetes иначе может взять закэшированный образ. 
- В манифесте используется переменная `${REG}`: идентификатор реестра меняется при пересоздании `infra`, поэтому он не хранится в репозитории. При деплое манифест прогоняется через `envsubst`.

### 10.3 Содержимое файла `k8s/app/service.yaml`

```yaml
apiVersion: v1
kind: Service
metadata:
  name: app
  namespace: app
  labels:
    app.kubernetes.io/name: app
spec:
  type: NodePort
  selector:
    app.kubernetes.io/name: app
  ports:
    - name: http
      port: 80
      targetPort: http
      nodePort: 30080
```

Сервис типа `NodePort` нужен потому, что `ALB` балансирует между нодами, а не между подами. Цепочка портов:

```
ALB :80  ->  нода :30080 (NodePort)  ->  под :8080 (containerPort)
```

`port: 80` - порт сервиса внутри кластера, по нему к приложению обращаются другие поды через `ClusterIP`. `targetPort: http` - имя порта контейнера (`8080`). `nodePort: 30080` - фиксированный порт на каждой ноде, его и использует балансировщик.

`nodePort` указан явно: `ALB` настроен на `30080`, и случайно выданный порт из диапазона `30000-32767` сломал бы связку. Явное значение делает конфигурацию предсказуемой.

### 10.4 Порядок применения

Команды выполняются при работающем туннеле и с настроенным `~/.kube/config`. Из каталога репозитория:

```bash
cd /srv/projects/final_project/final_project

kubectl apply -f k8s/namespaces.yaml

kubectl -n app create secret docker-registry yc-registry \
  --docker-server=cr.yandex \
  --docker-username=json_key \
  --docker-password="$(cat ~/.yc/authorized_key.json)"

export REG=$(terraform -chdir=infra output -raw registry_id)
   for f in k8s/app/*.yaml; do envsubst < "$f" | kubectl apply -f -; done
kubectl -n app rollout status deployment/app --timeout=180s
```

![](<Pasted image 20261129190254.png>)

- Предупреждение от `Pod Security Admission` по причине того, что у `namespace app` стоят метки:
  ```yaml
  pod-security.kubernetes.io/enforce: baseline
  pod-security.kubernetes.io/warn: restricted
  ```
  `enforce` проверяет по`baseline`, поэтому поды создались. `warn` дополнительно прогоняет проверку по `restricted` и печатает всё, что тому не соответствует. App `nginx` под `restricted` не проходит: контейнер работает от root, нет `allowPrivilegeEscalation=false`, не сброшены `capabilities`, не задан `seccompProfile`. `baseline` соответствует требованиям приложения, warn: `restricted` оставлен как напоминание о более строгом профиле.

Проверка:

```bash
kubectl -n app get pods -o wide
kubectl -n app get svc
kubectl -n app get secret yc-registry
kubectl -n app describe pod -l app.kubernetes.io/name=app | grep -A3 Events
```

![](<Pasted image 20261129191043.png>)

Два пода `Running 1/1`, сервис типа `NodePort` с портами `80:30080`, секрет `yc-registry` типа `kubernetes.io/dockerconfigjson`, в событиях подов нет ошибок `ImagePullBackOff`.

Дальше проверяется публикация приложения. Сначала слой Kubernetes, потом `ALB`:

```bash
export PROJECT=/srv/projects/final_project/final_project
export SSH_CONFIG=$PROJECT/compute/ansible/ssh_config
export ALB_IP=$(terraform -chdir=$PROJECT/compute output -raw alb_ip)
export BASTION_IP=$(terraform -chdir=$PROJECT/compute output -raw bastion_ip)
export NODE_D_IP=$(terraform -chdir=$PROJECT/compute output -json node_ips | jq -r '."node-d"')

# NodePort на ноде
ssh -F $SSH_CONFIG $NODE_D_IP \
  "curl -s -o /dev/null -w '%{http_code}\n' http://$NODE_D_IP:30080/healthz"

# через балансировщик изнутри сети
ssh -i ~/.ssh/id_k8s ansible@$BASTION_IP \
  "curl -s -o /dev/null -w '%{http_code}\n' http://$ALB_IP/"

# снаружи
curl -s -o /dev/null -w "%{http_code}\n" http://$ALB_IP/
```

![](<Pasted image 20261129191901.png>)

- `200` во всех трёх случаях.

`kube-proxy` в `kubespray` работает в режиме `ipvs`, поэтому `NodePort` не слушает `127.0.0.1`: проверять нужно по адресу ноды, иначе - `000` при работающем приложении. Убедиться, что сервис действительно видит поды:

```bash
kubectl -n app get svc app -o wide
kubectl -n app get endpoints app
```

![](<Pasted image 20261129191933.png>)

В `ENDPOINTS` должны два адреса подов с портом `8080`. Если `NodePort` отвечает, а `ALB` нет, проблема в балансировщике и его правилах, а не в приложении.

```bash
kubectl -n app get pods -o wide
```

![](<Pasted image 20261129192210.png>)

- Два пода Running 1/1 с IP из вывода выше и разными нодами. Так и должно быть при replicas: 2.

### 10.5 Как CD меняет версию

Деплой по тегу выполняется командой:

```bash
export REG=$(terraform -chdir=/srv/projects/final_project/final_project/infra output -raw registry_id)

yc container image list --registry-id $REG

kubectl -n app set image deploy/app app=cr.yandex/$REG/final-project-app:v1.0.0
kubectl -n app rollout status deploy/app --timeout=180s
kubectl -n app get pods -o wide
A=$(terraform -chdir=/srv/projects/final_project/final_project/compute output -raw alb_ip)
curl -s http://$A/ | grep -i версия
```

![](<Pasted image 20261129194003.png>)

`set image` меняет только образ в шаблоне пода, остальная конфигурация не трогается. Kubernetes создаёт новый `ReplicaSet` и постепенно заменяет поды.

##### Из браузера
```bash
cd /srv/projects/final_project/final_project
terraform -chdir=compute output -raw alb_ip
```

![](<Pasted image 20261129194257.png>)

---
## 11. Установка и настройка мониторинга

### 11.1 Что разворачивается

Мониторинг ставится одним Helm-релизом `kube-prometheus-stack`:

```
prometheus-operator и CRD      управление Prometheus и Alertmanager
Prometheus                     сбор и хранение метрик, retention 6 часов
Alertmanager                   маршрутизация алертов
Grafana                        дашборды, вход через /grafana
node-exporter                  метрики нод: CPU, память, диск, сеть
kube-state-metrics             состояние объектов Kubernetes
25 дашбордов                    поставляются чартом как ConfigMap
```

`Prometheus`, `Alertmanager`, `Grafana`, `node-exporter` и дашборды вручную не настраивались, всё приходит из чарта. Задача состояла только в минимальной адаптации под ограничения стенда и квот.

### 11.2 Команда установки

Команды выполняются при работающем туннеле. Namespace `monitoring` раньше создан манифестом `k8s/namespaces.yaml` с меткой `pod-security.kubernetes.io/enforce: privileged`.

```bash
cd /srv/projects/final_project/final_project

helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

helm upgrade --install kube-prometheus-stack prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --version 93.7.0 \
  -f k8s/monitoring/values-kube-prometheus-stack.yaml \
  --wait --timeout 10m
```

![](<Pasted image 20261129194737.png>)

Версия чарта фиксирована: `93.7.0`. Без фиксации следующая установка может притащить другую версию Grafana и сломать совместимость дашбордов.

`--wait` ждёт готовности всех подов, таймаут `10m` нужен потому, что первый запуск тянет большие образы `Prometheus` и `Grafana`.

### 11.3 Содержимое файла  `k8s/monitoring/values-kube-prometheus-stack.yaml`

```yaml
prometheus:
  prometheusSpec:
    retention: 6h
    resources:
      requests:
        cpu: 100m
        memory: 512Mi
      limits:
        cpu: 500m
        memory: 1Gi
    storageSpec: {}

grafana:
  enabled: true
  persistence:
    enabled: false
  serviceMonitor:
    enabled: false
  service:
    type: NodePort
    nodePort: 30081
  grafana.ini:
    server:
      root_url: "%(protocol)s://%(domain)s/grafana"
      serve_from_sub_path: true
  resources:
    requests:
      cpu: 100m
      memory: 256Mi
    limits:
      cpu: 500m
      memory: 1Gi

alertmanager:
  enabled: true
  alertmanagerSpec:
    retention: 6h
    resources:
      requests:
        cpu: 20m
        memory: 64Mi
      limits:
        cpu: 100m
        memory: 128Mi


kubeEtcd:
  enabled: false
kubeControllerManager:
  enabled: false
kubeScheduler:
  enabled: false
kubeProxy:
  enabled: false

prometheus-node-exporter:
  resources:
    requests:
      cpu: 20m
      memory: 32Mi
    limits:
      cpu: 100m
      memory: 64Mi
```

#### Комментарии

- **Retention `6h` и пустой `storageSpec`.** Диск ноды `20 ГБ`, PVC не выделяется, и `Prometheus` использует `emptyDir`. Данные исчезают при пересоздании пода, для учебного стенда этого достаточно: метрики нужны на время сессии. Хранение дольше потребовало бы PVC и контроля квоты дисков.

- **Grafana на `NodePort 30081`.** `ALB` обращается к нодам по их адресам, а не к `ClusterIP`, поэтому сервису нужен порт на ноде. `30081` выбран заранее и зафиксирован в `compute/alb.tf` как порт бэкенда.

- **`serve_from_sub_path: true` и `root_url`.** Grafana доступна не с корня, а по пути `/grafana`. Без этих настроек она генерирует ссылки от корня и ломает редиректы: пользователь попадает на `/login`, которого на балансировщике нет.

- **`serviceMonitor.enabled: false` для Grafana.** Цель с метриками самой Grafana висела в состоянии `down`: чарт ожидает метрики по одному пути, образ `13.x` отдаёт их иначе. Метрики Grafana для стенда не критичны, поэтому цель отключена, чтобы в `Prometheus` не было красных.

- **Отключённые `kubeEtcd`, `kubeControllerManager`, `kubeScheduler`, `kubeProxy`.** На `kubespray` эти компоненты слушают метрики на `127.0.0.1` внутри ноды, `Prometheus` из пода до них не доходит. Включёнными они дали бы четыре постоянно красных таргета (`Kube-proxy` на kubespray слушает метрики на 127.0.0.1:10249).

- **Ресурсы.** Grafana `13` потребляет больше памяти, чем предыдущие версии. При лимите `256 МБ` она падала с `OOMKilled` и перезапускалась, из-за чего вход в интерфейс отдавал ошибку upstream. Лимит поднят до `1 ГБ`, запросы до `256 МБ`.

### 11.4 Проверка установки

```bash
kubectl -n monitoring get pods
kubectl -n monitoring get svc kube-prometheus-stack-grafana
helm -n monitoring list
```

![](<Pasted image 20261129194849.png>)

- Восемь подов в `Running`, сервис Grafana `NodePort 80:30081`.

Цели Prometheus проверяются в его собственном интерфейсе, который не публикуется наружу:

```bash
kubectl -n monitoring port-forward svc/kube-prometheus-stack-prometheus 9090:9090
```

и открыть `http://localhost:9090/targets`.  21 `target` , все `UP`.

![](<Pasted image 20261129195909.png>)

Grafana:

```bash
kubectl -n monitoring get secret kube-prometheus-stack-grafana \
  -o jsonpath="{.data.admin-password}" | base64 -d; echo
```

![](<Pasted image 20261129195602.png>)

Логин `admin`, пароль - из вывода.

### 11.5 Дашборды

Чарт ставит `25` дашбордов, они лежат в `ConfigMap` с меткой `grafana_dashboard=1`, sidecar Grafana загружает их автоматически.

##### В отчёте:

| Дашборд                                             | Что видно                             |
| --------------------------------------------------- | ------------------------------------- |
| `Kubernetes / Compute Resources / Cluster`          | CPU и память по кластеру, три ноды    |
| `Kubernetes / Compute Resources / Namespace (Pods)` | поды приложения в namespace `app`     |
| `Node Exporter / Nodes`                             | диск, память, нагрузка на каждой ноде |
| `Kubernetes / API server`                           | запросы к API, задержки               |
| `CoreDNS`                                           | DNS-запросы                           |

### 11.6 Доступ через балансировщик

```bash
export ALB_IP=$(terraform -chdir=/srv/projects/final_project/final_project/compute output -raw alb_ip)
```

Адрес берётся из `terraform output`, после пересоздания балансировщика он меняется.

```
http://$ALB_IP/grafana/login
```

![](<Pasted image 20261129201200.png>)

![](<Pasted image 20261129201306.png>)

![](<Pasted image 20261129201339.png>)

---

## Часть IV. CI/CD

## 12. CI/CD: два пайплайна

### 12.1 Разделение ответственности

```
репозиторий final_project. 
workflow terraform: 
- pull_request -> выполняет fmt, init, validate, plan. Результат - комментарий с планом в PR, инфраструктура не меняется + комментарий. 
- push в main -> запускается после мержа, выполняет те же шаги и затем apply сохранённого плана. Результат - изменения применяются в облаке

репозиторий final-project-app.  
workflow app: 
- push в main -> build: checkout, вычисляет тег sha-<7 символов>, docker login, docker build с APP_VERSION и BUILD_DATE, push двух тегов. deploy: не запускается
- тег v* (версии) -> build: тег берётся из имени тега, образ собирается и пушится, deploy: запускается на self-hosted раннере, kubectl set image, rollout status, список подов
```

- Обычный коммит только собирает образ. Деплой привязан к тегу, поэтому недоделанный код не попадает в кластер.
- Тег вычисляется один раз. Для коммита это `sha-<short>`, для тега - сам тег. Дальше значение используется и в сборке, и в деплое через `needs.build.outputs.tag`
- Пуш двух тегов. Уникальный тег нужен для трассировки, `latest` для ручных проверок.
- Деплой идёт с раннера на бастионе. API кластера закрыт, поэтому `runs-on: self-hosted`; на раннере лежит `~/.kube/config`.
- Секреты. `docker login` использует `YC_SA_KEY_JSON`, путь образа собирается из переменной `YC_REGISTRY_ID`.

Пайплайны не пересекаются: коммит в инфраструктурный репозиторий не собирает приложение, а коммит в приложение не запускает Terraform. 

На момент контрольной раскатки триггеры Terraform-пайплайна выключал. 

### 12.2 Секреты и переменные
   
##### **final_project**
   
| Имя                     | Тип      | Назначение                                     |
| ----------------------- | -------- | ---------------------------------------------- |
| `YC_SA_KEY_JSON`        | secret   | ключ сервисного аккаунта для провайдера Yandex |
| `AWS_ACCESS_KEY_ID`     | secret   | статический ключ для S3-бэкенда                |
| `AWS_SECRET_ACCESS_KEY` | secret   | секрет того же ключа                           |
| `YC_CLOUD_ID`           | variable | идентификатор облака                           |
| `YC_FOLDER_ID`          | variable | идентификатор каталога                         |
| `ADMIN_CIDR`            | variable | адрес, с которого разрешён `ssh` на бастион    |
| `STATE_BUCKET`          | variable | имя бакета со стейтами                         |
| `SSH_PUBLIC_KEY`        | variable | публичный ключ для ВМ                          |

![](<Pasted image 20261129202026.png>)

![](<Pasted image 20261129202009.png>)

##### **final-project-app**
   
| Имя              | Тип      | Назначение                       |
| ---------------- | -------- | -------------------------------- |
| `YC_SA_KEY_JSON` | secret   | вход в реестр для `docker login` |
| `YC_REGISTRY_ID` | variable | идентификатор реестра            |

![](<Pasted image 20261129201909.png>)

![](<Pasted image 20261129201928.png>)

   - Секреты и переменные разделены: то, что нужно скрывать, лежит в `Secrets` и скрывается в логах; идентификаторы и адреса - в `Variables`, их видно и удобно править.
   
   - Идентификатор сервисного аккаунта `tf_sa_id` в CI не передаётся.  `bootstrap` в пайплайне не участвует, у него локальное состояние. Значение задаётся в `bootstrap/terraform.tfvars` при ручной подготовке.
   
  -  Секрет с `kubeconfig` не нужен. Деплой выполняется на `self-hosted` раннере, где конфиг уже лежит в `~/.kube/config`.

##### Значения секретов и переменных:

```bash
cd /srv/projects/final_project/final_project

terraform -chdir=bootstrap output -raw access_key; echo
terraform -chdir=bootstrap output -raw secret_key; echo
cat ~/.yc/authorized_key.json

И переменные: TF_SA_ID, YC_CLOUD_ID, YC_FOLDER_ID, ADMIN_CIDR, STATE_BUCKET, SSH_PUBLIC_KEY.
```

### 12.3 Содержимое файла  `/final_project/.github/workflows/terraform.yml` из репозитория инфраструктуры:

```yaml
name: terraform

on:
  pull_request:
    paths:
      - "infra/**"
      - "compute/**"
      - ".github/workflows/terraform.yml"
  push:
    branches: [main]
    paths:
      - "infra/**"
      - "compute/**"
      - ".github/workflows/terraform.yml"

permissions:
  contents: read
  pull-requests: write

env:
  TF_IN_AUTOMATION: "true"
  AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
  AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
  YC_SA_KEY_JSON: ${{ secrets.YC_SA_KEY_JSON }}

jobs:
  terraform:
    if: github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix:
        root: [infra, compute]
    defaults:
      run:
        working-directory: ${{ matrix.root }}
    steps:
      - uses: actions/checkout@v4

      - uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: "1.17.0"

      - name: ключ сервисного аккаунта
        working-directory: .
        run: |
          mkdir -p ~/.yc
          printf '%s' "$YC_SA_KEY_JSON" > ~/.yc/authorized_key.json
          chmod 600 ~/.yc/authorized_key.json

      - name: публичный ssh-ключ
        if: matrix.root == 'compute'
        working-directory: .
        env:
          SSH_PUBLIC_KEY: ${{ vars.SSH_PUBLIC_KEY }}
        run: |
          mkdir -p .ssh
          printf '%s\n' "$SSH_PUBLIC_KEY" > .ssh/id_k8s.pub

      - name: backend.hcl
        env:
          STATE_BUCKET: ${{ vars.STATE_BUCKET }}
        run: |
          cat > .backend.hcl <<EOF
          bucket     = "$STATE_BUCKET"
          key        = "${{ matrix.root }}/terraform.tfstate"
          region     = "ru-central1"
          access_key = "$AWS_ACCESS_KEY_ID"
          secret_key = "$AWS_SECRET_ACCESS_KEY"

          endpoints = {
            s3 = "https://storage.yandexcloud.net"
          }

          skip_region_validation      = true
          skip_credentials_validation = true
          skip_requesting_account_id  = true
          skip_s3_checksum            = true
          EOF

      - name: terraform.tfvars
        env:
          YC_CLOUD_ID: ${{ vars.YC_CLOUD_ID }}
          YC_FOLDER_ID: ${{ vars.YC_FOLDER_ID }}
          ADMIN_CIDR: ${{ vars.ADMIN_CIDR }}
        run: |
          if [ "${{ matrix.root }}" = "infra" ]; then
            cat > terraform.tfvars <<EOF
          cloud_id   = "$YC_CLOUD_ID"
          folder_id  = "$YC_FOLDER_ID"
          admin_cidr = "$ADMIN_CIDR"
          EOF
          else
            cat > terraform.tfvars <<EOF
          cloud_id            = "$YC_CLOUD_ID"
          folder_id           = "$YC_FOLDER_ID"
          state_access_key    = "$AWS_ACCESS_KEY_ID"
          state_secret_key    = "$AWS_SECRET_ACCESS_KEY"
          ssh_public_key_path = "$GITHUB_WORKSPACE/.ssh/id_k8s.pub"
          EOF
          fi

      - name: fmt
        run: terraform fmt -check -recursive .

      - name: init
        run: terraform init -input=false -backend-config=.backend.hcl

      - name: validate
        run: terraform validate -no-color

      - name: plan
        run: |
          terraform plan -no-color -input=false -out=tfplan
          terraform show -no-color tfplan > plan.txt

      - name: комментарий с планом
        if: github.event_name == 'pull_request'
        uses: actions/github-script@v7
        with:
          script: |
            const fs = require('fs');
            const root = '${{ matrix.root }}';
            let plan = fs.readFileSync(`${root}/plan.txt`, 'utf8');
            if (plan.length > 60000) {
              plan = plan.slice(0, 60000) + '\n... план обрезан';
            }
            const body = [
              `### terraform plan: ${root}`,
              '```',
              plan,
              '```',
            ].join('\n');
            await github.rest.issues.createComment({
              owner: context.repo.owner,
              repo: context.repo.repo,
              issue_number: context.issue.number,
              body,
            });

      - name: apply
        if: github.event_name == 'push' && github.ref == 'refs/heads/main'
        run: terraform apply -no-color -input=false -auto-approve tfplan
```

Комментарии к решениям:

- **`paths` ограничивают запуск.** Изменение `README.md` или манифестов в `k8s/` не запускает Terraform. Срабатывают только `infra`, `compute` и сам файл workflow.
- **`bootstrap` в матрице отсутствует.** У него локальное состояние, а бакет создаётся этим же модулем, поэтому автоматическое применение в CI не имеет смысла.
- **`if` для fork-PR.** У пулл-реквеста из чужого репозитория нет доступа к секретам. Без этой проверки джоб упал бы на пустом ключе.
- **Матрица `[infra, compute]`.** Два модуля проверяются параллельно. Если один упал, второй всё равно доходит до конца (`fail-fast: false`).
- **`backend.hcl` генерируется на ходу.** В репозитории файла нет, потому что в нём ключи доступа к бакету.
- **`tfvars` генерируется из переменных.** Конфигурация собирается из секретов и переменных окружения, а не хранится в коде. Для `infra` это `cloud_id`, `folder_id` и `admin_cidr`, для `compute` ещё плюсом ключи доступа к состоянию и путь к публичному ключу.
- **`permissions` ограничены.** `contents: read` и `pull-requests: write`: токен только для чтения кода и записи комментариев, без лишних прав.
- **План публикуется комментарием в PR.** Это пример pull request с комментариями, который требуется в задании.
- **`apply` только на push в `main`.** На PR инфраструктура не меняется, выполняется только план. Применяется тот же `tfplan`, что был построен в этом прогоне.
  
https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions#onpushpull_requestpull_request_targetpathspaths-ignore
https://docs.github.com/en/actions/using-workflows/events-that-trigger-workflows
https://github.com/hashicorp/setup-terraform
https://github.com/actions/github-script
https://developer.hashicorp.com/terraform/tutorials/automation/github-actions
https://docs.github.com/en/actions/security-guides/security-hardening-for-github-actions
https://developer.hashicorp.com/terraform/language/backend/s3
https://www.runatlantis.io/


### 12.4 Содержимое файла `/final_project/app/.github/workflows/app.yml` в репозитории приложения

```yaml
name: app

on:
  push:
    branches: [main]
    tags: ["v*"]

permissions:
  contents: read

env:
  IMAGE: cr.yandex/${{ vars.YC_REGISTRY_ID }}/final-project-app

jobs:
  build:
    runs-on: ubuntu-latest
    outputs:
      tag: ${{ steps.meta.outputs.tag }}
    steps:
      - uses: actions/checkout@v4

      - name: тег
        id: meta
        run: |
          if [[ "${GITHUB_REF}" == refs/tags/v* ]]; then
            echo "tag=${GITHUB_REF#refs/tags/}" >> "$GITHUB_OUTPUT"
          else
            echo "tag=sha-${GITHUB_SHA::7}" >> "$GITHUB_OUTPUT"
          fi

      - name: вход в реестр
        env:
          YC_SA_KEY_JSON: ${{ secrets.YC_SA_KEY_JSON }}
        run: printf '%s' "$YC_SA_KEY_JSON" | docker login --username json_key --password-stdin cr.yandex

      - name: сборка
        run: |
          docker build \
            --build-arg APP_VERSION=${{ steps.meta.outputs.tag }} \
            --build-arg BUILD_DATE="$(date -u +%F)" \
            -t "$IMAGE:${{ steps.meta.outputs.tag }}" \
            -t "$IMAGE:latest" .

      - name: push
        run: |
          docker push "$IMAGE:${{ steps.meta.outputs.tag }}"
          docker push "$IMAGE:latest"

  deploy:
    if: startsWith(github.ref, 'refs/tags/v')
    needs: build
    runs-on: self-hosted
    steps:
      - name: деплой
        run: |
          kubectl -n app set image deploy/app app=$IMAGE:${{ needs.build.outputs.tag }}
          kubectl -n app rollout status deploy/app --timeout=180s
          kubectl -n app get pods -o wide
```

Логика:

- **Тег вычисляется в одном шаге.** Для коммита это `sha-<7 символов>`, для тега - сам тег. Дальше значение передаётся в сборку и в деплой через `needs.build.outputs.tag`.
- **Пуш двух тегов.** Уникальный тег нужен для трассировки и отката, `latest` - для ручных проверок. При сборке тега `latest` перезаписывается, но уникальный тег остаётся.
- **Деплой только по тегу.** Обычный коммит собирает образ, но не трогает кластер: это защита от случайного деплоя недоделанного кода.
- **`runs-on: self-hosted`.** Деплой идёт с раннера на бастионе, потому что API кластера не опубликован в интернет. Если раннер не в сети, job ждёт его регистрации.
- **`permissions: contents: read`.** Токену нужен только доступ на чтение репозитория, запись не требуется: образ уходит в реестр, а не в GitHub.
- **`checkout` только в `build`.** Деплою код не нужен, он работает с кластером и готовым образом.

### 12.5 Self-hosted runner на бастионе

Установка выполняется один раз. Токен регистрации одноразовый и живёт около часа, его выдают в настройках репозитория: `Settings` -> `Actions` -> `Runners` -> `New self-hosted runner`.

Сначала на рабочей машине готовится `kubeconfig` для бастиона. Адрес API меняется с `127.0.0.1` на приватный адрес мастера, потому что на бастионе туннель не нужен: он и так внутри сети.

```bash
cd /srv/projects/final_project/final_project
   
export PROJECT=/srv/projects/final_project/final_project
export SSH_CONFIG=$PROJECT/compute/ansible/ssh_config
export MASTER_IP=$(terraform -chdir=$PROJECT/compute output -raw master_ip)
export BASTION_IP=$(terraform -chdir=$PROJECT/compute output -raw bastion_ip)
   
ssh -F $SSH_CONFIG $MASTER_IP 'sudo cat /etc/kubernetes/admin.conf' > /tmp/admin.conf
sed -i "s#server: https://.*:6443#server: https://$MASTER_IP:6443#" /tmp/admin.conf
chmod 600 /tmp/admin.conf
scp -F $SSH_CONFIG /tmp/admin.conf bastion:/tmp/admin.conf
```

Дальше на бастионе: `kubeconfig` на место и `kubectl` той же версии, что кластер.

```bash
ssh -F $PROJECT/compute/ansible/ssh_config bastion

install -d -m 700 ~/.kube
install -m 600 /tmp/admin.conf ~/.kube/config
rm -f /tmp/admin.conf

curl -sL -o /tmp/kubectl https://dl.k8s.io/release/v1.31.4/bin/linux/amd64/kubectl
sudo install -m 755 /tmp/kubectl /usr/local/bin/kubectl

kubectl get nodes
```

![](<Pasted image 20261129203228.png>)

Установка раннера, тоже на бастионе:

```bash
mkdir -p ~/actions-runner && cd ~/actions-runner

curl -sL -o runner.tar.gz \
  https://github.com/actions/runner/releases/download/v2.338.2/actions-runner-linux-x64-2.338.2.tar.gz
tar xzf runner.tar.gz

./config.sh --unattended \
  --url https://github.com/ArturP1rozhkov/final-project-app \
  --token "$RUNNER_TOKEN" \
  --name bastion-runner \
  --labels self-hosted,linux,x64 \
  --work _work

sudo ./svc.sh install ansible
sudo ./svc.sh start
```

`RUNNER_TOKEN` экспортируется в терминале перед `config.sh`; в отчёт он не попадает, потому что одноразовый. Получен в настройках GitHub 

![](<Pasted image 20261129203939.png>)

![](<Pasted image 20261129204233.png>)

Проверка службы:

```bash
sudo ./svc.sh install ansible
sudo ./svc.sh start
systemctl status 'actions.runner.*' --no-pager | head -8

kubectl -n app get pods
```

![](<Pasted image 20261129204504.png>)

![](<Pasted image 20261129204522.png>)

### 12.6 Проверка пайплайнов

**Terraform pipeline.** Создан PR из ветки `test-pipeline` с одной строкой изменений в `infra/network.tf`. Бот оставил два комментария, `terraform plan: infra` и `terraform plan: compute`, оба с `No changes`. После мержа запустился `apply`, тоже `No changes`. Это подтверждает, что репозиторий и облако совпадают.

**CI приложения.** Пуш в `main` собрал образ с тегом `sha-c28f90e` и отправил его в реестр.

**CD.** Тег `v1.0.0` собрал образ `v1.0.0`, отправил его в реестр и выполнил деплой на `self-hosted` раннере. Проверка:

```bash
kubectl -n app get deploy app -o jsonpath='{.spec.template.spec.containers[0].image}'
# cr.yandex/crp26i4moi0bf5lak046/final-project-app:v1.0.0

curl -s http://$ALB_IP/ | grep Версия
# Версия сборки: v1.0.0
```

Секреты в публичном репозитории:

- хранятся в `GitHub Secrets`, в git не попадают и маскируются в логах;
- workflow не используют `pull_request_target`, поэтому PR из форка не получает секреты;
- в `.github/workflows/terraform.yml` стоит явная проверка на fork-PR;
- права токена ограничены: `contents: read`, `pull-requests: write`.

Рекомендуется защита ветки `main` с обязательным PR: без неё тот, у кого есть право записи, может изменить workflow и вывести секреты. В текущей итерации защита не включена, чтобы не блокировать работу одного участника.

### 12.8 Текущее состояние триггеров

Перед контрольной раскаткой триггеры Terraform-пайплайна временно отключены в файле `/final_project/.github/workflows/terraform.yml`:

```yaml
on:
  workflow_dispatch:
```

Репозиторий и облако в этот момент расходятся, адреса перенесены в `infra`, но ещё не применены, и автоматический `apply` на пуш мог бы пересоздать ресурсы на живом стенде.

После раскатки возвращается финальный блок:

```yaml
on:
  pull_request:
    paths:
      - "infra/**"
      - "compute/**"
      - ".github/workflows/terraform.yml"
  push:
    branches: [main]
    paths:
      - "infra/**"
      - "compute/**"
      - ".github/workflows/terraform.yml"
```

Проверка после включения: любой пуш в `main` запускает workflow и заканчивается `No changes`, значит репозиторий и облако синхронизированы. 

![](<Pasted image 20261129210604.png>)

И отработка GitHub Actions:

![](<Pasted image 20261129210529.png>)

### 12.9 PR с планом

```bash
cd /srv/projects/final_project/final_project
git checkout -b test-plan  # добавляю строку-комментарий в infra/network.tf
git add .
git commit -am "Проверка plan в PR"
git push -u origin test-plan
```

![](<Pasted image 20261129211049.png>)

##### Создаю PR в github
![](<Pasted image 20261129211155.png>)

![](<Pasted image 20261129211611.png>)

##### После Merged

![](<Pasted image 20261129211735.png>)
```text
terraform plan: infra и terraform plan: compute: No changes. Your infrastructure matches the configuration. Terraform has compared your real infrastructure against your configuration and found no differences, so no changes are needed.
```

   Вернул ветку в main
   ```bash
   cd /srv/projects/final_project/final_project
   git checkout main
   git pull
   ```

### 12.10 CI приложения

```bash
cd /srv/projects/final_project/app

# правка в файле index.html, чтобы был коммит. Добавил: CI приложения

git add -A
git commit -m "Проверка сборки образа"
git push
```

![](<Pasted image 20261129212654.png>)

##### GitHub Action отработал

![](<Pasted image 20261129212728.png>)

##### Обновленный образ приложения запушен а реестр Yandex Cloud (верхний на скрине)

![](<Pasted image 20261129212906.png>)

### 12.11 CD приложения

```bash
cd /srv/projects/final_project/app
git tag -f v1.0.1 
git push -f origin v1.0.1   # запушил образ с тегом 1.0.1
```

![](<Pasted image 20261129213217.png>)

##### Проверка:
```bash
kubectl -n app get deploy app -o jsonpath='{.spec.template.spec.containers[0].image}{"\n"}'
curl -s http://51.250.12.50/ | grep -i версия
```

![](<Pasted image 20261129213334.png>)

##### В браузере:
![](<Pasted image 20261129213422.png>)


---
## Часть V. Проверки

## 13. Проверки работоспособности

### 13.1 Что и как проверяется

| Проверка | Команда | Ожидаемый результат |
|---|---|---|
| кластер живой | `kubectl get nodes` | три ноды `Ready`, версия `v1.31.4` |
| приложение запущено | `kubectl -n app get pods` | два пода `Running 1/1` |
| сервис опубликован | `kubectl -n app get svc` | `NodePort 80:30080` |
| балансировщик видит цели | консоль, целевая группа | две цели `HEALTHY` |
| приложение снаружи | `curl http://$ALB_IP/` | `200`, версия из тега |
| healthcheck приложения | `curl http://$ALB_IP/healthz` | `200` |
| Grafana снаружи | `curl http://$ALB_IP/grafana/login` | `200` |
| Prometheus собирает | `http://localhost:9090/targets` | 21 цель, все `UP` |
| дашборды есть | Grafana, Browse | 25 дашбордов, панели с данными |
| мониторинг живой | `kubectl -n monitoring get pods` | восемь подов `Running` |
### 13.2 Проверки сетевой связности изнутри VPC

Переменные `$BASTION_IP`, `$ALB_IP` и `$MASTER_IP` берутся из `terraform output`, `$SSH_CONFIG` - путь к файлу `compute/ansible/ssh_config`, который создаёт `run.sh generate`. Они должны быть экспортированы в текущем терминале.

```bash
export PROJECT=/srv/projects/final_project/final_project
export SSH_CONFIG=$PROJECT/compute/ansible/ssh_config
export BASTION_IP=$(terraform -chdir=$PROJECT/compute output -raw bastion_ip)
export ALB_IP=$(terraform -chdir=$PROJECT/compute output -raw alb_ip)
export MASTER_IP=$(terraform -chdir=$PROJECT/compute output -raw master_ip)
export NODE_D_IP=$(terraform -chdir=$PROJECT/compute output -json node_ips | jq -r '."node-d"')
export NODE_E_IP=$(terraform -chdir=$PROJECT/compute output -json node_ips | jq -r '."node-e"')
```

```bash
# кластер виден с бастиона
ssh -i ~/.ssh/id_k8s ansible@$BASTION_IP "kubectl get nodes"

# приложение и Grafana через ALB, изнутри сети
ssh -i ~/.ssh/id_k8s ansible@$BASTION_IP "
  curl -s -o /dev/null -w 'app     %{http_code}\n' http://$ALB_IP/
  curl -s -o /dev/null -w 'health  %{http_code}\n' http://$ALB_IP/healthz
  curl -s -o /dev/null -w 'grafana %{http_code}\n' http://$ALB_IP/grafana/login
"

# исходящий трафик через NAT-шлюз
ssh -F $SSH_CONFIG $MASTER_IP "curl -s -o /dev/null -w '%{http_code}\n' https://github.com"
```

Ожидаемо: три ноды в состоянии `Ready`, `200` от приложения, `/healthz` и Grafana, `200` от `github.com` с мастера. Если последняя команда возвращает `000`, маршрут в `NAT`-шлюз не работает и узлы не смогут скачивать образы.

### 13.3 Проверки через NodePort

```bash
ssh -F $SSH_CONFIG $NODE_D_IP 'curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:30080/healthz'
ssh -F $SSH_CONFIG $NODE_E_IP 'curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:30081/grafana/login'
```

Эти команды проверяют слой Kubernetes без балансировщика: если `NodePort` отвечает, а `ALB` нет, проблема в балансировщике и его правилах.

---
## Экономика и снос


![](<Pasted image 20261130205415.png>)

## Часть VI. Экономика и снос

## 14. Экономика стенда

### 14.1 Фактическая стоимость

Детализация за 20-30 ноября: итого `1408.15 ₽`. В эти дни стенд работал не всё время. Были и полные сутки под нагрузкой, и будние дни с простоем с выключенными ВМ. Средняя стоимость за период составила около `140 ₽/сутки`.

По детализации за 28-30 ноября, когда стенд работал полностью, набежало `918.83 ₽` за двое суток: около `19 ₽/час` и `459 ₽/сутки`.

Структура расхода за 20-30 ноября:

| Продукт                              | Потребление в час | Стоимость, руб |
| ------------------------------------ | ----------------- | -------------- |
| `ALB`, обработка запросов (`LCU`)    | `286.84`          | `734.49`       |
| `Compute`, RAM preemptible           | `1564.97` GB      | `129.89`       |
| `Compute`, vCPU preemptible `50%`    | `482.50` ядра     | `114.40`       |
| `NAT`-шлюз                           | `206.75`          | `81.73`        |
| `Compute`, HDD, GB                   | `12415.03`        | `59.59`        |
| Публичный IP `ALB`                   | `204.71`          | `53.95`        |
| Публичный динамический IP            | `212.36`          | `55.96`        |
| Статический IP балансировщика        | `139.32`          | `47.42`        |
| `Compute`, SSD                       | `2055.31` GB      | `40.90`        |
| `NLB` (от первого варианта схемы)    | `16.50`           | `15.18`        |
| `KMS`, версия ключа и операции       | `525.21` key      | `4.32`         |
| Container Registry, хранение и `GET` | `3.38` GB         | `0.04`         |

Сумма строк чуть меньше итога: остальное - операции `Object Storage`, `DNS` и служебные запросы.

### 14.2 Из чего складывается 

```
обработка запросов ALB       больше половины счёта
vCPU и RAM четырёх ВМ        около 245 ₽ за период
NAT-шлюз                     около 82 ₽
диски HDD и SSD              около 100 ₽
публичные адреса             около 157 ₽
реестр, KMS, хранилище       около 5 ₽
```

`ALB` тарифицируется не только за адрес, но и за `LCU` - единицы обработки запросов: новые соединения, активные соединения, объём обработанных данных и правила. Даже при небольшом трафике и регулярных healthcheck'ах это дало основную статью расхода. При выборе `NLB` в первом варианте схемы балансировщик стоил `15 ₽` за период, но требовал открытого `NodePort` на весь интернет.
### 14.3 Как экономил

- **`Preemptible` и `50%` гарантированной доли vCPU.** Основная экономия на вычислениях: обычные ВМ стоили бы втрое дороже.
- **Разделение состояний.** `compute` сносится между этапами, сеть, реестр и адреса остаются.
- **Retention `6h` и `emptyDir`.** Нет `PVC`, метрики не накапливаются.
- **Остановка вместо удаления.** `yc compute instance stop` прекращает плату за vCPU и RAM, диски и адреса продолжают тарифицироваться.

### 14.4 Что стоит денег при выключенном стенде

Диски, статические адреса, бакет и ключ `KMS` тарифицируются независимо от состояния ВМ. Кроме того, `ALB` продолжает считать `LCU`, пока существует балансировщик, даже если приложение за ним не работает. Поэтому при длительном перерыве выгоднее `terraform destroy` в `compute`, а `infra` оставить: расход останется только на диск бакета и адрес бастиона.

---

## 15. Инструкция по сносу инфраструктуры

### 15.1 Порядок и почему он такой

```
1. compute   - ВМ, балансировщик, целевые группы
2. infra     - сеть, подсети, группы безопасности, реестр, адреса
3. bootstrap - сервисные аккаунты, ключ KMS, бакет со стейтами
```

Порядок обязателен. Если сначала снести `infra`, Terraform в `compute` потеряет сеть и подсети, на которые ссылается, и следующий `apply` или `destroy` будет ругаться на отсутствующие ресурсы. `bootstrap` идёт последним, потому что удаляет бакет, в котором лежат состояния `infra` и `compute`: после этого восстановить их невозможно.

### 15.2 Снос вычислительной части

```bash
cd /srv/projects/final_project/final_project/compute

terraform plan -destroy
terraform destroy
```

Что удаллось: бастион, мастер, две ноды, целевая группа, два бэкенда, роутер, виртуальный хост, балансировщик. Сеть, реестр и резервные адреса остаются, они в `infra`. Резервные адреса продолжают тарифицироваться до сноса `infra`.

Проверка:

```bash
yc compute instance list
yc alb load-balancer list
```

![](<Pasted image 20261130212920.png>)

### 15.3 Снос платформы

```bash
cd /srv/projects/final_project/final_project/infra
export REG=$(terraform output -raw registry_id)

# Terraform не удаляет образы: реестр снимется только пустым
yc container image list --registry-id $REG

```

![](<Pasted image 20261130213120.png>)

```
# если образы нужны, сохранить заранее
docker login --username json_key --password-stdin cr.yandex < ~/.yc/authorized_key.json
docker pull cr.yandex/$REG/final-project-app:v1.0.1

# удалить все образы
for id in $(yc container image list --registry-id $REG --format json | jq -r '.[].id'); do
  yc container image delete --id "$id"
done

yc container image list --registry-id $REG
```

![](<Pasted image 20261130213634.png>)

```
terraform plan -destroy
terraform destroy
```

Удалены сеть, подсети, `NAT`-шлюз, таблица маршрутизации, три группы безопасности с правилами, реестр образов и два резервных адреса.

Проверка:

```bash
yc vpc network list
yc vpc address list
yc container registry list
```

![](<Pasted image 20261130213854.png>)
### 15.4 Снос bootstrap

```bash
cd ../bootstrap

terraform plan -destroy
terraform destroy
```

Удалятся сервисный аккаунт `tf-backend`, его привязки, ключ `KMS` и S3-бакет вместе со всеми состояниями. После этого шага от Terraform-проекта не остаётся ничего, кроме сервисного аккаунта `tf-terraform`, созданного вручную.

### 15.5 Если нужно оставить бакет со стейтами

Иногда `bootstrap` сносить не нужно: бакет небольшой, стоит копейки, а состояния могут пригодиться. Тогда надо выполнить только шаги 15.2 и 15.3, а `bootstrap` оставить. При следующей раскатке `infra` и `compute` подхватят существующий бакет.

### 15.6 Ручные остатки

Terraform удаляет только то, что создал. Проверка вручную:

```bash
yc vpc address list          # резервные адреса
yc container image list      # образы в реестрах
```

Сервисный аккаунт `tf-terraform` и его ключ создавались вручную и вне Terraform. Если стенд сносится окончательно, то надо удалить и их:

```bash
yc iam service-account delete --id "$SA_ID"
rm ~/.yc/authorized_key.json
```

![](<Pasted image 20261130214711.png>)

- Ошибка отсутствие доступа потому, что сервисный аккаунт с правами на чтение бакета удален

![](<Pasted image 20261130214651.png>)

---
## Часть VII. Выводы

## 16. Ограничения и выводы

### 16.1 Ограничения решения

1. **Публичные адреса много раз попадали в нерабочий пул. ** Оба адреса неоднократно были недоступны снаружи. Помогло пересоздание балансировщика несколько раз, обращение в поддержку проблем не решили. В ответ было сказано о внешних ограничениях за пределами облака. Из чего я сделал вывод об экспериментах регулятора. Это отняло ОЧЕНЬ много времени.
2. **Один `control plane`.** Для учебного стенда достаточно, но в продакшене нужны три мастера и `etcd` на трёх нодах. Для реализации этого в текущей схеме потребуется отдельный плейбук и настройка балансировки API.
3. **Блокировка состояния не настроена.** При `use_lockfile` Object Storage вернул `AccessDenied` на объект `*.tflock`. В документации сказано о поддержке условной записи, но на практике это не сработало. Официальный способ блокировки в Yandex Cloud - отдельная база `YDB`, для стенда это избыточно. Решил: конфигурацию применяет один оператор. Тем более что выполнял весь проект с одного устройства.
4. **Состояние `bootstrap` локальное.** Оно не переживает потерю рабочей папки. Альтернатива - перенос в бакет после первого применения.
5. **Метрики `etcd`, `controller-manager`, `scheduler` и `kube-proxy` не собираются.** На `kubespray` они слушают `127.0.0.1`; для их сбора нужны изменения параметров запуска `control plane` и настройка TLS-авторизации.
6. **`TLS` не настроен.** Приложение и Grafana доступны по `HTTP`, сертификата нет. Такое решение только для учебного стенда. В продакшене нужен сертификат и слушатель `HTTPS` на балансировщике.
7. **`Preemptible` ВМ.** Облако может остановить их в любой момент, для учебного стенда это приемлемо. Но можно получить отказ стенда в любой момент.

### 16.2 Результат:

Инфраструктура воспроизводима: три модуля Terraform, состояние в S3, кластер на `kubespray`, приложение в отдельном репозитории, мониторинг из одного чарта и два пайплайна `GitHub Actions`. После ручной подготовки, которая выполняется один раз, стенд поднимается и сносится командами.

### 16.3 Выводы по ходу построения инфраструктуры стенда:

- **Разделение по жизненному циклу важнее разделения по типу ресурса.** Сеть, адреса и реестр должны переживать пересоздание ВМ, иначе каждый эксперимент начинается с нуля.
- **CI/CD для инфраструктуры требует дисциплины.** Несинхронизированный репозиторий и живое облако - опасный сценарий: pipeline применяет то, что написано, и может снести лишнее. Отсюда правило: перед пушем проверять, что код и состояние совпадают.
- **Приватный кластер и публичный CI - разные сети.** Принято архитектурное решение о деплой из CI. Для этого требуется раннер внутри VPC.
- **Диагностика по слоям экономит время.** Проверки изнутри `VPC`, через `NodePort` и снаружи позволяют отделить проблему приложения от проблемы балансировщика и от проблемы пула адресов.

Ответ ТП облака для сведения:

![](<Pasted image 20261129112952.png>)
