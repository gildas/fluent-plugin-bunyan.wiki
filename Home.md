Welcome to the fluent-plugin-bunyan wiki!


Patching the fluentd-elasticsearch image.

Microk8s still uses v2.2.0, so we will patch that one:

```
docker pull k8s.gcr.io/fluentd-elasticsearch:v2.2.0
```

```
docker run -d --name fluentd-elasticsearch k8s.gcr.io/fluentd-elasticsearch:v2.2.0
```

```
docker exec -it fluentd-elasticsearch gem install fluent-plugin-bunyan
```

```
docker commit fluentd-elasticsearch gildas/fluentd-elasticsearch:v2.2.0
```

```
docker push gildas/fluentd-elasticsearch:v2.2.0
```

```
docker stop fluentd-elasticsearch
```

```
docker rm fluentd-elasticsearch
```
