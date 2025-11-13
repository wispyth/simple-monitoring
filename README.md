# simple-monitoring: Стек мониторинга (Prometheus + Grafana)

Данный репозиторий демонстрирует развертывание стека мониторинга с помощью `docker-compose`. Он включает **Prometheus** (для сбора метрик), **Grafana** (для визуализации) и **Node Exporter** (для сбора метрик хост-машины).

## Что было сделано

Вся конфигурация описана в файле `docker-compose.yml` и запускает три основных сервиса в одной Docker-сети (`monitoring-net`):

* **Prometheus**:
    * Доступен по порту `http://localhost:9090`.
    * Настроен с помощью `prometheus/prometheus.yml` для сбора метрик (scrape) с двух целей:
        1.  `prometheus` (самого себя).
        2.  `node-exporter` (метрики CPU/RAM/Disk хоста).

* **Grafana**:
    * Доступна по порту `http://localhost:3000`.
    * Логин и пароль: `admin` / `admin`.
    * Благодаря `grafana/provisioning/datasources/datasource.yml`, **Prometheus уже автоматически настроен** как источник данных по умолчанию.

* **Node Exporter**:
    * Доступен по порту `9100`.
    * Собирает метрики о "здоровье" вашей хост-машины (CPU, RAM, использование диска и т.д.) и отдает их Prometheus.

## Как проверить

1.  Клонируйте репозиторий:
    ```bash
    git clone https://github.com/wispyth/simple-monitoring.git
    cd simple-monitoring
    ```

2.  Запустите стек в фоновом режиме:
    ```bash
    docker compose up -d
    ```
    (Эта команда запустит все 3 контейнера)

3.  **Проверьте Prometheus:**
    * Откройте `http://localhost:9090` в браузере.
    * Перейдите в `Status` -> `Targets`.
    * Вы должны увидеть, что `prometheus` и `node-exporter` имеют статус **UP** (зеленый).

4.  **Проверьте Grafana (и создайте дашборд):**
    * Откройте `http://localhost:3000` в браузере.
    * Войдите, используя `admin` / `admin`.
    * Источник данных Prometheus уже должен быть настроен.
    * **Импортируем готовый дашборд:**
        1.  Нажмите на `+` (Create) в левой панели -> `Import dashboard`.
        2.  В поле "Import via grafana.com" введите ID: **`1860`** (это ID популярного дашборда "Node Exporter Full").
        3.  Нажмите `Load`.
        4.  На следующей странице внизу выберите ваш источник данных `Prometheus` и нажмите `Import`.

5.  **Готово!** Вы должны увидеть полный дашборд с метриками CPU, RAM и диска вашего компьютера.

### Как всё остановить

Чтобы остановить и удалить все контейнеры, выполните:

```bash
docker compose down
```