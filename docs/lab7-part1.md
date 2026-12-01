# Лабораторная работа 7 (часть 1). ToDo backend в minikube

Студент: Кадыркулова Амина, группа COMSE-24

## Задание 1. Запуск minikube и знакомство с кластером

![СКРИН 1: kubectl get nodes -o wide и kubectl get pods -n kube-system](img/screen1.jpg)

**Сколько узлов в кластере?**
В кластере один узел с именем `minikube`, он выполняет роль control-plane и одновременно запускает рабочие Pod-ы.

**Компоненты control plane в списке kube-system:**
`kube-apiserver`, `etcd`, `kube-scheduler` и `kube-controller-manager`.

## Задание 2. Pod без Deployment

![СКРИН 2: kubectl get pods до и после удаления nginx-test](img/screen2.jpg)

**Появился ли Pod снова после удаления? Почему?**
Нет, `nginx-test` не появился снова. Pod был создан напрямую, и за ним не следит ни ReplicaSet, ни Deployment, поэтому после удаления некому создать замену.

## Задание 3. Backend: Deployment + Service

![СКРИН 3: kubectl get all](img/screen3.jpg)

![СКРИН 4: ответ backend в браузере (/health)](img/screen4.jpg)

Манифест: [k8s/backend.yaml](../k8s/backend.yaml)

## Задание 4. Самовосстановление

![СКРИН 5: kubectl get pods -w](img/screen5.jpg)

**Совпадает ли имя нового Pod со старым?**
Нет. Удалённый Pod назывался `todo-backend-556c999887-6m9bg`, а новый получил имя `todo-backend-556c999887-vlljk`. Это новый Pod, а не восстановленный старый.

**Кто создал новый Pod и почему? В чём отличие от задания 2?**
Новый Pod создал ReplicaSet, которым управляет Deployment. Он сравнил желаемое число реплик (2) с фактическим (1) и запустил недостающий Pod. В задании 2 у `nginx-test` не было контроллера, поэтому после удаления он не вернулся.
