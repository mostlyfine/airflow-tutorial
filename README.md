# Overview
This is a simple setup for Apache Airflow using Docker Compose.

- [Running Airflow in Docker — Airflow 3\.1\.6 Documentation](https://airflow.apache.org/docs/apache-airflow/stable/howto/docker-compose/index.html)
- [Apache airflow をコンテナで構築する【docker compose】 \#Docker \- Qiita](https://qiita.com/v1tam1n/items/246b533234a49045a38e)
- [Airflowはすごいぞ！100行未満で本格的なデータパイプライン \#Python \- Qiita](https://qiita.com/hankehly/items/1f02a34740276d1b8f0f)


# initial setup

```
curl -LfO https://airflow.apache.org/docs/apache-airflow/stable/docker-compose.yaml
mkdir {dags,logs,plugins,config}
echo -e "AIRFLOW_UID=$(id -u)\nAIRFLOW_GID=0" > .env
```

## use specific version
```
curl -LfO 'https://airflow.apache.org/docs/apache-airflow/2.10.5/docker-compose.yaml'
```

## first run

```
docker compose up airflow-init
```

# start all services

```
docker compose up -d
```

# use colima
over colima, you can set CPU and memory like below:
```
colima start --cpu 4 --memory 8
colima list
```

# cli
```
./airflow.sh info
./airflow tasks list <dag_id>
```

# all clear
```
docker compose down --volumes --rmi all
```
