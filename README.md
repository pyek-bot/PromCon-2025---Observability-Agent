# PromCon-2025: Observability-Agent
Tutorial for building your very own observability agent:

Setup:
1. OpenSearch MCP Server: https://github.com/opensearch-project/opensearch-mcp-server-py
2. Prometheus MCP Server: https://github.com/pab1it0/prometheus-mcp-server
3. OpenTelemetry Demo Application: https://github.com/opensearch-project/opentelemetry-demo
4. OpenSearch ml-commons: https://github.com/opensearch-project/ml-commons/

Tutorial: 
1. Clone the OpenTelemetry Demo Application
2. cd into the repo and run `docker-compose up`. This starts the demo application. 
2. Clone the Prometheus MCP server. Populate the `.env` file with the connection details as shown in the example file.
```
# Prometheus configuration
PROMETHEUS_URL=http://localhost:9090

# Optional: Custom MCP configuration
PROMETHEUS_MCP_SERVER_TRANSPORT=http # Choose between http, stdio, sse. If undefined, stdio is set as the default transport.

# Optional: Only relevant for non-stdio transports
PROMETHEUS_MCP_BIND_HOST=localhost # if undefined, 127.0.0.1 is set by default.
PROMETHEUS_MCP_BIND_PORT=8181 # if undefined, 8080 is set by default.
```
3. Run the promtheus mcp server: `python -m prometheus_mcp_server.main`
3. Clone the OpenSearch MCP server. Export the necessary environment variables.
```
export OPENSEARCH_URL=https://localhost:9200
export OPENSEARCH_USERNAME={{username}}
export OPENSEARCH_PASSWORD={{password}}
```
4. Run the OpenSearch mcp server: `python -m mcp_server_opensearch --transport stream`
4. Clone the ml-commons repo. `./gradlew run`. This starts the OpenSearch cluster which will be used for the agent framework
5. Setup the Model
```
POST /_plugins/_ml/models/_register
{
  "name": "My Bedrock Claude 3.7 model",
  "function_name": "remote",
  "description": "test model",
  "connector": {
    "name": "My Claude3.7 connector",
    "description": "my test connector",
    "version": 1,
    "protocol": "aws_sigv4",
    "parameters": {
      "region": "us-east-1",
      "service_name": "bedrock",
      "model": "us.anthropic.claude-3-7-sonnet-20250219-v1:0"
    },
    "credential": {
      "access_key": "{{access_key}}",
      "secret_key": "{{secret_key}}",
      "session_token": "{{session_token}}"
    },
    "actions": [
      {
        "action_type": "predict",
        "method": "POST",
        "url": "https://bedrock-runtime.${parameters.region}.amazonaws.com/model/${parameters.model}/converse",
        "headers": {
          "content-type": "application/json"
        },
        "request_body": "{\"system\":[{\"text\":\"${parameters.system_prompt}\"}],\"messages\":[${parameters._chat_history:-}{\"role\":\"user\",\"content\":[{\"text\":\"${parameters.prompt}\"}]}${parameters._interactions:-}]${parameters.tool_configs:-}}"
      }
    ],
    "client_config": {
      "max_retry_times": -1,
      "retry_backoff_millis": 15000,
      "retry_backoff_policy": "constant"
    }
  }
}
```

Note down the model_id.

For more info, see https://docs.opensearch.org/latest/ml-commons-plugin/api/model-apis/register-model/

6. Setup the mcp connectors
```
POST /_plugins/_ml/connectors/_create
{
  "name":        "My prometheus server",
  "description": "Connects to the external MCP server for prometheus tools",
  "version":     1,
  "protocol":    "mcp_streamable_http",
  "url":         "http://localhost:8181"
}

Note down the connector_id.

POST /_plugins/_ml/connectors/_create
{
  "name":        "My opensearch server",
  "description": "Connects to the external MCP server for OpenSearch tools",
  "version":     1,
  "protocol":    "mcp_streamable_http",
  "url":         "http://localhost:9900"
}

Note down the connector_id.
```

For more info, see https://docs.opensearch.org/latest/ml-commons-plugin/agents-tools/mcp/index/

7. Register the PER Agent
```
POST /_plugins/_ml/agents/_register
{
  "name": "PER Claude 3.7 (SearchIndex)",
  "type": "plan_execute_and_reflect",
  "description": "this is a test agent",
  "llm": {
    "model_id": "{{model_id}}",
    "parameters": {
      "prompt": "${parameters.question}"
  }},
  "memory": {
    "type": "conversation_index"
  },
  "parameters": {
    "_llm_interface": "bedrock/converse/claude",
        "mcp_connectors": [
      {
        "mcp_connector_id": "{{prometheus_connector_id}}"
      },
      {
        "mcp_connector_id": "{{opensearch_connector_id}}"
      }
    ]
  },
  "app_type": "os_chat"
}
```

Note down the agent_id.

For more info, see https://docs.opensearch.org/latest/ml-commons-plugin/agents-tools/agents/plan-execute-reflect/

8. Simulate a failure scenario by enabling a feature flag: https://opentelemetry.io/docs/demo/feature-flags/

8. Execute the PER Agent
```
POST /_plugins/_ml/agents/{{agent_id/_execute?async=true
{
  "parameters": {
    "question": "{{question}}" 
  }
}

Note down the task_id.
```

9. Poll the task status and wait for result
```
GET /_plugins/_ml/tasks/{{task_id}}
```

10. (Optional) Look into the memory & messages
```
# Memory
GET /_plugins/_ml/memory/{{memory_id}}

# Messages
GET /_plugins/_ml/memory/{{memory_id}}/messages

# Traces
GET /_plugins/_ml/memory/message/{{message_id}}/traces
```

For more info, see https://docs.opensearch.org/latest/ml-commons-plugin/api/memory-apis/index/
