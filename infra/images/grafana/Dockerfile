FROM grafana/grafana:13.4.1@sha256:5733544633c2af3000acf7cb689848aaa9a87f8562d15e3f27b3f0f1341263a7

USER root

RUN apk upgrade --no-cache

COPY infra/local/grafana/provisioning/ /etc/grafana/provisioning/
COPY infra/local/grafana/dashboards/ /etc/grafana/dashboards/gridguard/

USER 472
