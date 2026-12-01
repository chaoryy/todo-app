# Лаб 7 (ч. 2) — ConfigMap, Secret, probes, scale, rolling update

Кадыркулова Амина, COMSE-24

## 1. `/health`

![скрин 1](img2/1.jpg)

`/health` отдаёт `200 OK` (`{"status":"ok"}`) — на него завязаны probes.

## 2. ConfigMap и Secret

![скрин 2](img2/2.jpg)

— [configmap.yaml](../k8s/configmap.yaml), [secret.example.yaml](../k8s/secret.example.yaml)
Base64 — кодирование, а не шифрование (`base64 -d` декодирует за секунду), а история Git хранит секреты навсегда. В репо только `CHANGE_ME`, Secret создан через `kubectl create secret generic`.

## 3. `envFrom` и `rollout restart`

![скрин 3](img2/3.jpg)

— [backend.yaml](../k8s/backend.yaml)
Правка ConfigMap не меняет template Pod и не запускает rollout, а env читаются при старте. `LOG_LEVEL=debug` появился только после `kubectl rollout restart deployment/todo-backend`.

## 4. Probes

![скрин 4](img2/4.jpg)

При `readinessProbe` на `/wrong` новый Pod остался `Running 0/1` (`Readiness probe failed: 404`) и был снят с `EndpointSlice`. Readiness убирает трафик, перезапускает только `livenessProbe`; старые Pod'ы жили, пока новый не готов.

## 5. Масштабирование

![скрин 5](img2/5.jpg)

Ревизия пишется при смене `.spec.template` (образ входит, реплики — нет), поэтому `kubectl scale` историю не тронул, а `kubectl set image` добавил. В [backend.yaml](../k8s/backend.yaml) задано `replicas: 3`.

## 6. Rolling update и откат

![скрин 6](img2/6.jpg)

Обновление до `1.1` (`maxSurge: 1`, `maxUnavailable: 0`) прошло без простоя (`v1.1: версия в /health`), образ `1.1` зафиксирован в [backend.yaml](../k8s/backend.yaml). Тег `9.9` ушёл в `ImagePullBackOff`, старые Pod'ы не гасились из-за `maxUnavailable: 0`, а `kubectl rollout undo` вернул рабочую ревизию.
