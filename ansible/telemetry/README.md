Open telemetry collector setup 2024/05
=====

Open telemetry allows to send traces and metrics to various dashboard system. Including Elastic
search. The current config in system-code sends data to elastic search.

# java agent

OTLP instrumentation is actived for Java/Spring services by adding these parameters to java command

-javaagent:/tmp/opentelemetry-javaagent.jar -Dotel.traces.exporter=otlp
-Dotel.metrics.exporter=otlp \
-Dotel.service.name=[myservicename]

We install the java agent jar in /tmp. It can be moved elsewhere on the server if /tmp appears to be 
unreliable.

Python and Nodejs backend use a different method that requires adding dependencies. Also see
ansible/deployment for each stack.

# Python

Instrumentations for Python (especially Flask stack) is activated by adding these line to the python
command

opentelemetry-instrument \
--traces_exporter otlp \
--metrics_exporter otlp \
--service_name kparserv1 \
--exporter_otlp_endpoint 0.0.0.0:4317 \

The otlp instrument auto detect if the framework is Flask or another popular framework.

# Nodejs

Instrumentations for Nodejs service (especially Express stack) requires a specific JS
initialization. See example in FFR_back and sousbackv2. It could be also done from system-code by
loading a generic JS code.

node --require tracer.js myapp.js

However adding instrumentation directly source code allows more customization later, than loading a
generic tracer.

# Real User Monitoring (RUM)

Front end application can also be instrumented (TODO). Same as Nodejs application it can be a
generic external JS or included in the source.

# OTLP Collector

On each server there is an Open Telemetry Collector (otelcol.service). It listens to the Java ,
Python and nodejs instrumentations. It receives these signal and dispatch them to various backend
called exporters. 

Debug is a local exporter (show in system log)
otlp/elastic is targeting an elasticsearch stack. 

We can add more exporters (jaeger, prometheus, grafana, kafka)

# Logging

As of today, Open Telemetry is not stable regarding logs. It is better to use Elastic search stack
directly. OTLP collector can exists alongside filebeat agents.