## Create Comment

### POST /comment/create/
```javascript
{
  "owner": "scalecube",
  "repo": "github-gateway",
  "issue_number": 1,
  "path": "src/examples/comment-template.md",
  "a-param": "some value"
}
```

## Status Update

### POST /pulls/status/update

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

## Create Web-Hook

### POST /webhooks/create

```javascript
{
  "owner": "scalecube",
  "repo": "github-gateway",
  "url":"http://my-server:port/any/path"
}
```

## Get Trace data

### GET /traces/get/:owner/:repo/:sha

### GET /traces/get/:owner/:repo/:sha/:filter