# Formix Observability Setup — Complete Reference

Everything needed to get logs (Loki), metrics (Prometheus), and traces (Jaeger) working
end-to-end, with microservices running from IntelliJ and infra running in Docker.

---

## PART 1 — Docker infra files

### `docker-compose.yml` (observability services — merge into your existing file)

```yaml
services:
  otel-collector:
    image: otel/opentelemetry-collector-contrib:0.102.0
    command: ["--config=/etc/otel-collector-config.yml"]
    volumes:
      - ./otel-collector-config.yml:/etc/otel-collector-config.yml:ro
    ports:
      - "4317:4317"   # OTLP gRPC — apps send traces here
      - "4318:4318"   # OTLP HTTP
    networks:
      - my_network
    restart: unless-stopped
    depends_on:
      - jaeger

  jaeger:
    image: jaegertracing/all-in-one:1.57
    ports:
      - "16686:16686"  # UI
      - "14250:14250"  # gRPC (OTel collector -> Jaeger)
    networks:
      - my_network
    restart: unless-stopped

  prometheus:
    image: prom/prometheus:v2.52.0
    extra_hosts:
      - "host.docker.internal:host-gateway"   # needed on Linux; harmless on Mac/Windows
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - prometheus_data:/prometheus
    ports:
      - "9090:9090"
    networks:
      - my_network
    restart: unless-stopped

  loki:
    image: grafana/loki:2.9.8
    command: -config.file=/etc/loki/local-config.yaml
    volumes:
      - ./loki-config.yml:/etc/loki/local-config.yaml:ro
      - loki_data:/loki
    ports:
      - "3100:3100"
    networks:
      - my_network
    restart: unless-stopped

  promtail:
    image: grafana/promtail:2.9.8
    command: -config.file=/etc/promtail/config.yml
    volumes:
      - ./promtail-config.yml:/etc/promtail/config.yml:ro
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - /Users/you/formix-logs:/var/log/app-logs:ro   # <-- MUST match LOG_PATH env var below
    networks:
      - my_network
    restart: unless-stopped
    depends_on:
      - loki

  grafana:
    image: grafana/grafana:10.4.2
    ports:
      - "3000:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin
    volumes:
      - grafana_data:/var/lib/grafana
      - ./grafana/provisioning:/etc/grafana/provisioning:ro
    networks:
      - my_network
    restart: unless-stopped
    depends_on:
      - prometheus
      - loki
      - jaeger

volumes:
  pg_data:
  rabbitmq_data:
  redis_data:
  nexus_data:
  prometheus_data:
  loki_data:
  grafana_data:
```

> Replace `/Users/you/formix-logs` with one real folder on your machine. Same path
> goes into each IntelliJ run config as `LOG_PATH` (see Part 3).

---

### `loki-config.yml`

```yaml
auth_enabled: false
server:
  http_listen_port: 3100
common:
  instance_addr: 127.0.0.1
  path_prefix: /loki
  storage:
    filesystem:
      chunks_directory: /loki/chunks
      rules_directory: /loki/rules
  replication_factor: 1
  ring:
    kvstore:
      store: inmemory
schema_config:
  configs:
    - from: 2020-10-24
      store: tsdb
      object_store: filesystem
      schema: v13
      index:
        prefix: index_
        period: 24h
```

---

### `promtail-config.yml`

```yaml
server:
  http_listen_port: 9080
  grpc_listen_port: 0
positions:
  filename: /tmp/positions.yaml
clients:
  - url: http://loki:3100/loki/api/v1/push
scrape_configs:
  # microservices running in IntelliJ, writing JSON logs to a shared host folder
  - job_name: formix-microservices
    static_configs:
      - targets: [localhost]
        labels:
          job: spring-boot-app
          __path__: /var/log/app-logs/*.log

  # any dockerized infra containers (rabbitmq, postgres, etc.) — useful later
  - job_name: docker
    docker_sd_configs:
      - host: unix:///var/run/docker.sock
        refresh_interval: 5s
    relabel_configs:
      - source_labels: [__meta_docker_container_name]
        regex: "/(.*)"
        target_label: container_name
      - source_labels: [__meta_docker_container_label_com_docker_compose_service]
        target_label: compose_service
```

---

### `otel-collector-config.yml`

```yaml
receivers:
  otlp:
    protocols:
      grpc:
      http:
processors:
  batch:
exporters:
  debug:
    verbosity: basic
  otlp/jaeger:
    endpoint: jaeger:4317
    tls:
      insecure: true
service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [batch]
      exporters: [debug, otlp/jaeger]
```

---

### `prometheus.yml`

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s
scrape_configs:
  - job_name: 'formix-services'
    metrics_path: '/actuator/prometheus'
    static_configs:
      - targets:
          - 'host.docker.internal:8080'   # replace with each service's actual port
          - 'host.docker.internal:8081'
          - 'host.docker.internal:8082'
```

---

### `grafana/provisioning/datasources/datasources.yml`

```yaml
apiVersion: 1
datasources:
  - name: Prometheus
    uid: Prometheus
    type: prometheus
    access: proxy
    url: http://prometheus:9090
    isDefault: true
  - name: Loki
    uid: Loki
    type: loki
    access: proxy
    url: http://loki:3100
  - name: Jaeger
    uid: Jaeger
    type: jaeger
    access: proxy
    url: http://jaeger:16686
```

---

### `grafana/provisioning/dashboards/dashboards.yml`

```yaml
apiVersion: 1
providers:
  - name: Formix
    folder: Formix
    type: file
    updateIntervalSeconds: 30
    options:
      path: /etc/grafana/provisioning/dashboards/json
```

---

### `grafana/provisioning/dashboards/json/formix-overview.json`

```json
{
  "title": "Formix Overview",
  "schemaVersion": 39,
  "panels": [
    {
      "type": "timeseries",
      "title": "HTTP request rate by service",
      "gridPos": { "h": 8, "w": 12, "x": 0, "y": 0 },
      "datasource": { "type": "prometheus", "uid": "Prometheus" },
      "targets": [
        { "expr": "sum(rate(http_server_requests_seconds_count[1m])) by (service)" }
      ]
    },
    {
      "type": "timeseries",
      "title": "RabbitMQ consume duration (p95)",
      "gridPos": { "h": 8, "w": 12, "x": 12, "y": 0 },
      "datasource": { "type": "prometheus", "uid": "Prometheus" },
      "targets": [
        { "expr": "histogram_quantile(0.95, sum(rate(formix_rmq_consume_duration_seconds_bucket[5m])) by (le, service))" }
      ]
    },
    {
      "type": "logs",
      "title": "Live logs (all services)",
      "gridPos": { "h": 10, "w": 24, "x": 0, "y": 8 },
      "datasource": { "type": "loki", "uid": "Loki" },
      "targets": [
        { "expr": "{job=\"spring-boot-app\"} | json" }
      ]
    }
  ]
}
```

---

## PART 2 — Starter project files (Java/XML)

### `pom.xml` (add to starter)

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-registry-prometheus</artifactId>
</dependency>
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-tracing-bridge-otel</artifactId>
</dependency>
<dependency>
    <groupId>io.opentelemetry</groupId>
    <artifactId>opentelemetry-exporter-otlp</artifactId>
</dependency>
<dependency>
    <groupId>net.logstash.logback</groupId>
    <artifactId>logstash-logback-encoder</artifactId>
    <version>7.4</version>
</dependency>
<dependency>
    <groupId>org.codehaus.janino</groupId>
    <artifactId>janino</artifactId>
    <version>3.1.12</version>
</dependency>
```

---

### `src/main/resources/logback-spring.xml`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration scan="false">
    <springProperty scope="context" name="SERVICE_NAME" source="spring.application.name" defaultValue="unknown-service"/>
    <springProperty scope="context" name="LOGGING_FORMAT" source="logging.custom.format" defaultValue="PLAIN"/>
    <springProperty scope="context" name="LOG_PATH" source="logging.file.path" defaultValue="./logs"/>

    <!-- ====================================================== -->
    <!-- 1. Appender: PLAIN (text format, human-readable)       -->
    <!-- ====================================================== -->
    <appender name="CONSOLE_PLAIN" class="ch.qos.logback.core.ConsoleAppender">
        <encoder>
            <pattern>%d{yyyy-MM-dd HH:mm:ss.SSS} [%thread] [${SERVICE_NAME}] [%-5level]  [%X{traceId}] [%X{tenantId}] [%X{userId}] - %msg - [%logger{36}]%n</pattern>
        </encoder>
    </appender>

    <!-- ====================================================== -->
    <!-- 2. Appender: JSON (structured logs)                    -->
    <!-- ====================================================== -->
    <appender name="CONSOLE_JSON" class="ch.qos.logback.core.ConsoleAppender">
        <encoder class="net.logstash.logback.encoder.LogstashEncoder">
            <customFields>{"service":"${SERVICE_NAME}"}</customFields>
            <timestampPattern>yyyy-MM-dd HH:mm:ss.SSS</timestampPattern>
            <fieldNames>
                <version>[ignore]</version>
                <levelValue>[ignore]</levelValue>
                <timestamp>ts</timestamp>
                <message>msg</message>
                <logger>logger</logger>
                <thread>thread</thread>
            </fieldNames>
        </encoder>
    </appender>

    <!-- ====================================================== -->
    <!-- 3. Appender: CSV                                        -->
    <!-- ====================================================== -->
    <appender name="CONSOLE_CSV" class="ch.qos.logback.core.ConsoleAppender">
        <encoder class="ch.qos.logback.core.encoder.LayoutWrappingEncoder">
            <layout class="ch.qos.logback.classic.PatternLayout">
                <pattern>%d{"yyyy-MM-dd HH:mm:ss"},%level,${SERVICE_NAME},%logger,%msg%n</pattern>
            </layout>
        </encoder>
    </appender>

    <!-- ====================================================== -->
    <!-- 4. Appender: FILE_JSON — always active, feeds Promtail -->
    <!-- ====================================================== -->
    <appender name="FILE_JSON" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <file>${LOG_PATH}/${SERVICE_NAME}.log</file>
        <rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
            <fileNamePattern>${LOG_PATH}/${SERVICE_NAME}.%d{yyyy-MM-dd}.log</fileNamePattern>
            <maxHistory>7</maxHistory>
        </rollingPolicy>
        <encoder class="net.logstash.logback.encoder.LogstashEncoder">
            <customFields>{"service":"${SERVICE_NAME}"}</customFields>
            <fieldNames>
                <version>[ignore]</version>
                <levelValue>[ignore]</levelValue>
                <timestamp>ts</timestamp>
                <message>msg</message>
                <logger>logger</logger>
                <thread>thread</thread>
            </fieldNames>
        </encoder>
    </appender>

    <!-- ====================================================== -->
    <!-- Resolve which console appender to use                  -->
    <!-- ====================================================== -->
    <if condition='property("LOGGING_FORMAT").equalsIgnoreCase("JSON")'>
        <then><property name="APPENDER_REF" value="CONSOLE_JSON"/></then>
        <else>
            <if condition='property("LOGGING_FORMAT").equalsIgnoreCase("CSV")'>
                <then><property name="APPENDER_REF" value="CONSOLE_CSV"/></then>
                <else><property name="APPENDER_REF" value="CONSOLE_PLAIN"/></else>
            </if>
        </else>
    </if>

    <root level="INFO">
        <appender-ref ref="${APPENDER_REF}"/>
        <appender-ref ref="FILE_JSON"/>
    </root>
</configuration>
```

---

### `MDCKeys.java` (unchanged)

```java
public final class MDCKeys {
    private MDCKeys() {}
    public static final String TRACE_ID = "traceId";
    public static final String TENANT_ID = "tenantId";
    public static final String USER_ID = "userId";
    public static final String HEADER_TRACE_ID = "X-Trace-Id";
    public static final String HEADER_TENANT_ID = "X-Tenant-Id";
    public static final String HEADER_USER_ID = "X-User-Id";
    public static final Metadata.Key<String> TRACE_ID_KEY =
            Metadata.Key.of(TRACE_ID, Metadata.ASCII_STRING_MARSHALLER);
    public static final Metadata.Key<String> TENANT_ID_KEY =
            Metadata.Key.of(TENANT_ID, Metadata.ASCII_STRING_MARSHALLER);
    public static final Metadata.Key<String> USER_ID_KEY =
            Metadata.Key.of(USER_ID, Metadata.ASCII_STRING_MARSHALLER);
}
```

---

### `MDCLoggingUtility.java` (fixed: header copy-paste bug)

```java
@Slf4j
public class MDCLoggingUtility {

    public static void appendVariablesToMDC(JwtToken accessJwtToken, HttpServletRequest request) {
        String traceId = Optional.ofNullable(request.getHeader(MDCKeys.HEADER_TRACE_ID))
                .filter(StringUtils::isNotBlank)
                .orElseGet(() -> {
                    String generated = UUID.randomUUID().toString();
                    log.info("Generated new traceId={}", generated);
                    return generated;
                });
        MDC.put(MDCKeys.TRACE_ID, traceId);
        if (accessJwtToken != null && accessJwtToken.getUserBaseInfo() != null) {
            putIfPresent(MDCKeys.TENANT_ID, accessJwtToken.getUserBaseInfo().getTenantId());
            putIfPresent(
                    MDCKeys.USER_ID,
                    Optional.ofNullable(accessJwtToken.getUserBaseInfo().getId())
                            .map(UUID::toString)
                            .orElse(accessJwtToken.getUserBaseInfo().getEmail())
            );
        }
    }

    public static void populateMdcFromGrpcMetadata(Metadata headers) {
        String traceId = Optional
                .ofNullable(headers.get(MDCKeys.TRACE_ID_KEY))
                .filter(StringUtils::isNotBlank)
                .orElseGet(() -> {
                    String generated = UUID.randomUUID().toString();
                    log.info("Generated gRPC traceId={}", generated);
                    return generated;
                });
        putIfPresent(MDCKeys.TRACE_ID, traceId);
        putIfPresent(MDCKeys.TENANT_ID, headers.get(MDCKeys.TENANT_ID_KEY));
        putIfPresent(MDCKeys.USER_ID, headers.get(MDCKeys.USER_ID_KEY));
    }

    private static void putIfPresent(String key, String value) {
        if (StringUtils.isNotBlank(value)) {
            MDC.put(key, value);
        }
    }

    public static void removeVariablesFromMDCContext() {
        MDC.remove(MDCKeys.TRACE_ID);
        MDC.remove(MDCKeys.USER_ID);
        MDC.remove(MDCKeys.TENANT_ID);
    }

    // FIXED: was stamping TRACE_ID into all three headers
    public static HttpRequest addMDCVariablesToHttpHeaders(HttpRequest request) {
        return new HttpRequestWrapper(request) {
            @Override
            public HttpHeaders getHeaders() {
                HttpHeaders headers = new HttpHeaders();
                headers.addAll(super.getHeaders());
                addHeader(headers, MDCKeys.HEADER_TRACE_ID, MDC.get(MDCKeys.TRACE_ID));
                addHeader(headers, MDCKeys.HEADER_TENANT_ID, MDC.get(MDCKeys.TENANT_ID));
                addHeader(headers, MDCKeys.HEADER_USER_ID, MDC.get(MDCKeys.USER_ID));
                return headers;
            }
        };
    }

    private static void addHeader(HttpHeaders headers, String key, String value) {
        if (StringUtils.isNotBlank(value)) {
            headers.add(key, value);
        }
    }

    public static void populateFromRmqHeaders(MessageProperties props) {
        String traceId = getOrGenerate(props, MDCKeys.HEADER_TRACE_ID);
        putIfPresent(MDCKeys.TRACE_ID, traceId);
        putIfPresent(MDCKeys.TENANT_ID, (String) props.getHeader(MDCKeys.HEADER_TENANT_ID));
        putIfPresent(MDCKeys.USER_ID, (String) props.getHeader(MDCKeys.HEADER_USER_ID));
    }

    public static void putIfPresent(MessageProperties props, String key, String value) {
        if (StringUtils.isNotBlank(value)) {
            props.setHeader(key, value);
        }
    }

    private static String getOrGenerate(MessageProperties props, String key) {
        Object value = props.getHeader(key);
        if (value instanceof String str && StringUtils.isNotBlank(str)) {
            return str;
        }
        String generated = UUID.randomUUID().toString();
        log.debug("Generated RabbitMQ traceId={}", generated);
        return generated;
    }
}
```

---

### `HttpLoggingGenericFilter.java` (fixed: async-safe MDC clearing)

```java
@Component
public class HttpLoggingGenericFilter extends OncePerRequestFilter {
    @Override
    protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain filterChain)
            throws ServletException, IOException {
        JwtToken jwtToken = AuthContextUtil.getJwtFromSecurityContextOrNull();
        MDCLoggingUtility.appendVariablesToMDC(jwtToken, request);
        response.addHeader(MDCKeys.HEADER_TRACE_ID, MDC.get(MDCKeys.TRACE_ID));
        try {
            filterChain.doFilter(request, response);
        } finally {
            if (!request.isAsyncStarted()) {
                MDCLoggingUtility.removeVariablesFromMDCContext();
            }
        }
    }
}
```
> Note: SSE/async endpoints (e.g. AI service streaming) still need an `AsyncListener`
> registered on `request.getAsyncContext()` to re-apply/clear MDC around the async
> dispatch. Flagged as follow-up — not yet implemented.

---

### `HttpClientLoggingInterceptor.java` (unchanged)

```java
@Component
public class HttpClientLoggingInterceptor implements ClientHttpRequestInterceptor {
    @Override
    public ClientHttpResponse intercept(HttpRequest request, byte[] body, ClientHttpRequestExecution execution) throws IOException {
        HttpRequest httpRequest = MDCLoggingUtility.addMDCVariablesToHttpHeaders(request);
        return execution.execute(httpRequest, body);
    }
}
```

---

### `GrpcMdcClientInterceptor.java` (unchanged)

```java
public class GrpcMdcClientInterceptor implements ClientInterceptor {
    @Override
    public <ReqT, RespT> ClientCall<ReqT, RespT> interceptCall(MethodDescriptor<ReqT, RespT> methodDescriptor, CallOptions callOptions, Channel channel) {
        ClientCall<ReqT, RespT> delegate = channel.newCall(methodDescriptor, callOptions);
        return new ForwardingClientCall.SimpleForwardingClientCall<ReqT, RespT>(delegate) {
            @Override
            public void start(Listener<RespT> responseListener, Metadata headers) {
                addIfPresent(headers, MDCKeys.TRACE_ID_KEY, MDC.get(MDCKeys.TRACE_ID));
                addIfPresent(headers, MDCKeys.TENANT_ID_KEY, MDC.get(MDCKeys.TENANT_ID));
                addIfPresent(headers, MDCKeys.USER_ID_KEY, MDC.get(MDCKeys.USER_ID));
                super.start(responseListener, headers);
            }
        };
    }
    private void addIfPresent(Metadata headers, Metadata.Key<String> key, String value) {
        if (StringUtils.isNotBlank(value)) {
            headers.put(key, value);
        }
    }
}
```

---

### `GrpcMdcServerInterceptor.java` (unchanged)

```java
public class GrpcMdcServerInterceptor implements ServerInterceptor {
    @Override
    public <ReqT, RespT> ServerCall.Listener<ReqT> interceptCall(ServerCall<ReqT, RespT> serverCall, Metadata metadata, ServerCallHandler<ReqT, RespT> serverCallHandler) {
        MDCLoggingUtility.populateMdcFromGrpcMetadata(metadata);
        ServerCall.Listener<ReqT> delegate = serverCallHandler.startCall(serverCall, metadata);
        return new ForwardingServerCallListener.SimpleForwardingServerCallListener<ReqT>(delegate) {
            @Override
            public void onComplete() {
                MDCLoggingUtility.removeVariablesFromMDCContext();
                super.onComplete();
            }
            @Override
            public void onCancel() {
                MDCLoggingUtility.removeVariablesFromMDCContext();
                super.onCancel();
            }
        };
    }
}
```

---

### `MdcTaskDecorator.java` (unchanged)

```java
public class MdcTaskDecorator implements TaskDecorator {
    @Override
    public Runnable decorate(Runnable runnable) {
        Map<String, String> contextMap = MDC.getCopyOfContextMap();
        return () -> {
            try {
                if (contextMap != null) {
                    MDC.setContextMap(contextMap);
                }
                runnable.run();
            } finally {
                MDC.clear();
            }
        };
    }
}
```

---

### `RmqMessagePropertiesFactory.java` (unchanged — already stamps headers correctly)

```java
public class RmqMessagePropertiesFactory {
    public MessageProperties create(String correlationId) {
        MessageProperties props = new MessageProperties();
        props.setContentType(MessageProperties.CONTENT_TYPE_JSON);
        props.setMessageId(correlationId);
        putIfPresent(props, MDCKeys.HEADER_TRACE_ID, MDC.get(MDCKeys.TRACE_ID));
        putIfPresent(props, MDCKeys.HEADER_TENANT_ID, MDC.get(MDCKeys.TENANT_ID));
        putIfPresent(props, MDCKeys.HEADER_USER_ID, MDC.get(MDCKeys.USER_ID));
        return props;
    }
    private void putIfPresent(MessageProperties props, String key, String value) {
        if (StringUtils.isNotBlank(value)) {
            props.setHeader(key, value);
        }
    }
}
```

---

### `RabbitMqPublisher.java` (fixed: no MDC clear, metrics added)

```java
@Slf4j
public class RabbitMqPublisher {
    private final RabbitTemplate rabbitTemplate;
    private final RmqMessagePropertiesFactory propertiesFactory;
    private final MeterRegistry meterRegistry;

    public RabbitMqPublisher(RabbitTemplate rabbitTemplate,
                              RmqMessagePropertiesFactory propertiesFactory,
                              MeterRegistry meterRegistry) {
        this.rabbitTemplate = rabbitTemplate;
        this.propertiesFactory = propertiesFactory;
        this.meterRegistry = meterRegistry;
    }

    public void publish(RmqEvent rmqEvent) {
        verifyEvent(rmqEvent);
        this.publish(null, rmqEvent.getExchange(), rmqEvent.getRoutingKey(), rmqEvent.getPayload(), null);
    }

    public void publish(String tenantId, String exchange, String routingKey, Object payload, Message message) {
        String resolvedTenant = resolveTenant(tenantId);
        String resolvedExchange = StringUtils.isNotBlank(exchange) ? exchange : "";
        String messageCorrelationId = UUID.randomUUID().toString();
        CorrelationData correlationData = new CorrelationData(messageCorrelationId);
        Timer.Sample sample = Timer.start(meterRegistry);
        String outcome = "success";
        try {
            SimpleResourceHolder.bind(rabbitTemplate.getConnectionFactory(), resolvedTenant);
            if (message == null) {
                MessageProperties props = propertiesFactory.create(messageCorrelationId);
                message = rabbitTemplate.getMessageConverter().toMessage(payload, props);
            } else {
                if (message.getMessageProperties().getMessageId() == null) {
                    message.getMessageProperties().setMessageId(messageCorrelationId);
                }
                messageCorrelationId = message.getMessageProperties().getMessageId();
                correlationData = new CorrelationData(messageCorrelationId);
            }
            log.info("Preparing to publish message [tenant={}, exchange={}, routingKey={}, messageCorrelationId={}]",
                    resolvedTenant, resolvedExchange, routingKey, messageCorrelationId);
            rabbitTemplate.convertAndSend(resolvedExchange, routingKey, message, correlationData);
            log.info("Successfully published message [tenant={}, exchange={}, routingKey={}, messageCorrelationId={}]",
                    resolvedTenant, resolvedExchange, routingKey, messageCorrelationId);
        } catch (Exception e) {
            outcome = "failure";
            log.error("Failed to publish message [tenant={}, exchange={}, routingKey={}]",
                    resolvedTenant, resolvedExchange, routingKey, e);
            throw e;
        } finally {
            SimpleResourceHolder.unbind(rabbitTemplate.getConnectionFactory());
            log.info("Unbound tenant={} from connection factory after publish", resolvedTenant);
            sample.stop(Timer.builder("formix_rmq_publish_duration")
                    .tag("exchange", resolvedExchange)
                    .tag("routingKey", routingKey)
                    .tag("outcome", outcome)
                    .register(meterRegistry));
            // MDC intentionally NOT cleared here — publish() doesn't own the context,
            // the HTTP filter / gRPC interceptor / listener that set it does.
        }
    }
}
```

---

### `CustomMessageListener.java` (fixed: MDC cleared, metrics added)

```java
@Slf4j
public class CustomMessageListener implements MessageListener {
    private final MessageListener listenerBean;
    private final JwtTokenProviderManager jwtTokenProviderManager;
    private final String tenantId;
    private final MeterRegistry meterRegistry;

    public CustomMessageListener(MessageListener listenerBean,
                                  JwtTokenProviderManager jwtTokenProviderManager,
                                  String tenantId,
                                  MeterRegistry meterRegistry) {
        this.listenerBean = listenerBean;
        this.jwtTokenProviderManager = jwtTokenProviderManager;
        this.tenantId = tenantId;
        this.meterRegistry = meterRegistry;
    }

    @Override
    public void onMessage(Message message) {
        String messageId = message.getMessageProperties().getMessageId();
        MDCLoggingUtility.populateFromRmqHeaders(message.getMessageProperties());
        Timer.Sample sample = Timer.start(meterRegistry);
        String outcome = "success";
        try {
            Authentication authentication = jwtTokenProviderManager.getAuthenticatedServiceToken(tenantId);
            SecurityContextHolder.getContext().setAuthentication(authentication);
            message.getMessageProperties().setUserId(tenantId);
            listenerBean.onMessage(message);
            log.info("Message processed successfully. messageId={}", messageId);
        } catch (JsonProcessingException e) {
            outcome = "failure";
            log.error("Error while processing messageId={} : {}", messageId, e.getMessage(), e);
            throw new RuntimeException("Message processing failed", e);
        } catch (ParseException | JOSEException e) {
            outcome = "failure";
            log.error("Error while processing authenticating", e);
            throw new RuntimeException(e);
        } catch (Exception e) {
            // TODO (flagged, not yet fixed): this swallows the exception instead of
            // rethrowing — message gets ack'd as success and is lost, no DLQ routing.
            // Revisit properly in Phase 3 (Event-Driven Reliability).
            outcome = "failure";
            log.error("Error while processing authenticating", e);
        } finally {
            sample.stop(Timer.builder("formix_rmq_consume_duration")
                    .tag("outcome", outcome)
                    .register(meterRegistry));
            SecurityContextHolder.clearContext();
            MDCLoggingUtility.removeVariablesFromMDCContext();
            log.debug("SecurityContext and MDC cleared after messageId={}", messageId);
        }
    }
}
```

---

### `FormixMetricsAutoConfiguration.java` (new)

```java
@AutoConfiguration
@ConditionalOnClass(MeterRegistry.class)
public class FormixMetricsAutoConfiguration {

    @Bean
    MeterRegistryCustomizer<MeterRegistry> commonTags(
            @Value("${spring.application.name}") String serviceName) {
        return registry -> registry.config().commonTags("service", serviceName);
    }

    @Bean
    TimedAspect timedAspect(MeterRegistry registry) {
        return new TimedAspect(registry);
    }

    @Bean
    CountedAspect countedAspect(MeterRegistry registry) {
        return new CountedAspect(registry);
    }
}
```

> Wherever `RabbitMqPublisher` / `CustomMessageListener` beans are constructed in your
> starter's `RmqAutoConfiguration`, inject `MeterRegistry` into their constructors —
> it's a new required parameter for both classes above.

---

## PART 3 — Per-microservice setup (IntelliJ)

### `application.yml` additions (every service)

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health, prometheus, metrics
  metrics:
    tags:
      application: ${spring.application.name}
  tracing:
    sampling:
      probability: 1.0
  otlp:
    tracing:
      endpoint: http://localhost:4318/v1/traces
```

### IntelliJ Run/Debug Configuration — Environment Variables (every service)

```
LOGGING_CUSTOM_FORMAT=JSON        # or PLAIN if you prefer console readability; file always writes JSON
LOG_PATH=/Users/you/formix-logs   # must exactly match the Promtail volume mount in docker-compose.yml
```

Set these once per run configuration, or as an IntelliJ "Templates" default so every
new run config for every microservice inherits them automatically.

---

## PART 4 — Bring-up checklist

1. `docker compose up prometheus loki promtail grafana jaeger otel-collector`
2. Start one microservice from IntelliJ with the env vars above set
3. Hit a few of its endpoints, publish/consume at least one RabbitMQ message
4. Open `localhost:3000` → **Formix** folder → **Formix Overview** dashboard
   - Top-left panel: HTTP request rate should show a line for that service
   - Top-right panel: RabbitMQ consume duration should show data after at least one message
   - Bottom panel: live JSON logs should be streaming, filterable by `traceId`
5. Open `localhost:16686` (Jaeger) → select the service in the dropdown → traces should appear
6. Open `localhost:9090` (Prometheus) → **Status → Targets** → confirm the service shows `UP`

### Known follow-ups (not yet implemented, tracked from earlier in this session)
- Async/SSE `AsyncListener` for MDC on streaming endpoints (AI service)
- Swallowed-exception bug in `CustomMessageListener`'s generic `catch (Exception e)` — no DLQ routing yet (Phase 3 territory)
- Manual span creation for gRPC and RabbitMQ hops so traces stay continuous across HTTP → gRPC → RabbitMQ (currently only HTTP/RestTemplate/WebClient auto-instrumented)
