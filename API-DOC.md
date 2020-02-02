## Ping

### GET /server/ping/

---

## Pipeline Notifications

### POST /pipeline/notifications/
```javascript
{ 
	"owner":"scalecube",
	"repo":"github-gateway",
	"branch_name":"develop",
	"sha":"b4c13a4356d495af168069fa6691d871d5f32f65",
	"is_pull_request":false,
	"check_run_name":"Robo-Kit Deploy",
	"conclusion":"success",
	"status":"completed",
	"action":"completed",
	"namespace":"scalecube-github-gateway-develop",
	"pipeline_callback":"https://scalecube-github-gateway-develop.exchange.om2.com/pipeline/notifications/",
	"labeled":false,
	"action_type":"deploy"
}
```

---

## Create Comment

### POST /comment/:owner/:repo/
```javascript
{
  "owner": "scalecube",
  "repo": "github-gateway",
  "issue_number": 1,
  "path": "src/examples/comment-template.md",
  "a-param": "some value"
}
```

---

## Status Update

### POST /checks/status/:owner/:repo/:sha

```javascript
{
  "owner" : "scalecube", "repo": "github-gateway", "pr_number":1, "sha":"8133c9...",
  "statuses": [{
    "name" : "integration-testing",
    "status": "pending",
    "message"  : "initializing integration-testing"
  },{
    "name" : "performance-testing",
    "status": "pending",
    "message"  : "initializing performance-testing"
  }]
}
```

---

## Create Web-Hook

### POST /webhooks/create

```javascript
{
  "owner": "scalecube",
  "repo": "github-gateway",
  "url":"http://my-server:port/any/path"
}
```

### DEPLOY CONTEXT WEBHOOK

```javascript
{
  "owner": "scalecube",
  "repo": "github-gateway",
  "branch_name": "develop",
  "sha": "905de160be1c84e65dda76f4aaac557d861a5e4f",
  "is_pull_request": true,
  "check_run_name": "Robo-Kit Deploy (pull_request)",
  "conclusion": "success",
  "status": "completed",
  "action": "created",
  "issue_number": 9,
  "namespace": "scalecube-github-gateway-develop",
  "pipeline_callback": "https://scalecube-github-gateway-develop.exchange.om2.com/pipeline/notifications/",
  "labeled": true,
  "labels": [
    "DEPLOY"
  ],
  "action_type": "deploy"
}
```
---

## Add trace data

### POST /traces/add

```javascript
{
  "owner": "scalecube", "repo": "github-gateway", "sha": "0b654e...",
  "traces": [{
    "name" : "1",
    "type" : "scatter",
    "group": "latency",
    "x" : [ 1, 2 ],
    "y" : [ 4085252095, 4146069503]
  },{
    "name" : "2",
    "type" : "scatter",
    "group": "throughput",
    "x" : [ 1, 2],
    "y" : [ 408525209, 414669503]
  }]
}
```
---

## Get Trace data

### GET /traces/get/:owner/:repo/:sha

### GET /traces/get/:owner/:repo/:sha/:filter

---

