# Add Neuralwatt Provider Support

## Summary

This PR adds support for [Neuralwatt](https://neuralwatt.com), an OpenAI-compatible LLM inference provider, to Shelley.

## Changes

### `llm/oai/oai.go`
- Added `NeuralwattURL` constant (`https://api.neuralwatt.com/v1`)
- Added `NeuralwattAPIKeyEnv` constant (`NEURALWATT_API_KEY`)
- Added `Qwen3CoderNeuralwatt` model definition for `Qwen/Qwen3-Coder-480B-A35B-Instruct`
- Registered model in `ModelsRegistry`

### `models/models.go`
- Added `ProviderNeuralwatt` provider constant
- Added `NeuralwattAPIKey` field to `Config` struct
- Added `getNeuralwattURL()` method for gateway support
- Added model entry in `All()` with factory function

### `server/llmconfig.go`
- Added `NeuralwattAPIKey` field to `LLMConfig` struct

### `server/server.go`
- Pass `NeuralwattAPIKey` through to `models.Config`

### `cmd/shelley/main.go`
- Read `NEURALWATT_API_KEY` from environment
- Added gateway implicit key support for Neuralwatt

## Usage

```bash
export NEURALWATT_API_KEY="your-api-key"
shelley serve
# Select "qwen3-coder-neuralwatt" from the model dropdown
```

Or specify directly:
```bash
shelley serve --default-model qwen3-coder-neuralwatt
```

## Models Available

Neuralwatt currently serves:
- `Qwen/Qwen3-Coder-480B-A35B-Instruct` (added in this PR)
- `openai/gpt-oss-20b`
- `deepseek-ai/deepseek-coder-33b-instruct`

Additional models can be added following the same pattern.

## Testing

Manually verified the integration works by sending a test request to the Neuralwatt API endpoint.

### Tests to Add for Contribution

To meet Shelley's contribution standards, the following tests should be added:

#### 1. Unit Tests in `models/models_test.go`

Add test cases for the new model:

```go
// In TestByID, add:
{id: "qwen3-coder-neuralwatt", wantID: "qwen3-coder-neuralwatt", wantNil: false},

// In TestConfigGetURLMethods, add:
func TestConfigGetNeuralwattURL(t *testing.T) {
    // Test with no gateway
    cfg := &Config{}
    if cfg.getNeuralwattURL() != "" {
        t.Errorf("getNeuralwattURL with no gateway should return empty string, got %q", cfg.getNeuralwattURL())
    }

    // Test with gateway
    cfg.Gateway = "https://gateway.example.com"
    expected := "https://gateway.example.com/_/gateway/neuralwatt/v1"
    if cfg.getNeuralwattURL() != expected {
        t.Errorf("getNeuralwattURL with gateway should return %q, got %q", expected, cfg.getNeuralwattURL())
    }
}

// In TestManagerHasModel or TestFactory, add:
func TestNeuralwattFactory(t *testing.T) {
    // Test factory fails without API key
    cfg := &Config{}
    m := ByID("qwen3-coder-neuralwatt")
    if m == nil {
        t.Fatal("qwen3-coder-neuralwatt model not found")
    }
    _, err := m.Factory(cfg)
    if err == nil {
        t.Error("Factory should fail without NEURALWATT_API_KEY")
    }

    // Test factory succeeds with API key
    cfg.NeuralwattAPIKey = "test-key"
    svc, err := m.Factory(cfg)
    if err != nil {
        t.Fatalf("Factory failed with API key: %v", err)
    }
    if svc == nil {
        t.Fatal("Factory returned nil service")
    }
}
```

#### 2. Unit Tests in `llm/oai/oai_test.go`

Add model registration test:

```go
func TestNeuralwattModelRegistered(t *testing.T) {
    // Verify model is in registry
    found := false
    for _, m := range ModelsRegistry {
        if m.UserName == "qwen3-coder-neuralwatt" {
            found = true
            // Verify model fields
            if m.ModelName != "Qwen/Qwen3-Coder-480B-A35B-Instruct" {
                t.Errorf("unexpected ModelName: %s", m.ModelName)
            }
            if m.URL != NeuralwattURL {
                t.Errorf("unexpected URL: %s", m.URL)
            }
            if m.APIKeyEnv != NeuralwattAPIKeyEnv {
                t.Errorf("unexpected APIKeyEnv: %s", m.APIKeyEnv)
            }
            if !m.UseSimplifiedPatch {
                t.Error("UseSimplifiedPatch should be true for Qwen3 Coder")
            }
            break
        }
    }
    if !found {
        t.Error("qwen3-coder-neuralwatt not found in ModelsRegistry")
    }
}
```

#### 3. Integration Test (Optional, requires API key)

Add to `llm/oai/oai_test.go` with build tag:

```go
//go:build integration

func TestNeuralwattIntegration(t *testing.T) {
    apiKey := os.Getenv("NEURALWATT_API_KEY")
    if apiKey == "" {
        t.Skip("NEURALWATT_API_KEY not set")
    }

    svc := &Service{
        Model:  Qwen3CoderNeuralwatt,
        APIKey: apiKey,
    }

    req := &llm.Request{
        Messages: []llm.Message{
            {
                Role: llm.MessageRoleUser,
                Content: []llm.Content{
                    {Type: llm.ContentTypeText, Text: "Say hello in exactly 3 words."},
                },
            },
        },
    }

    ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
    defer cancel()

    resp, err := svc.Do(ctx, req)
    if err != nil {
        t.Fatalf("API request failed: %v", err)
    }

    if resp.Model == "" {
        t.Error("response missing model")
    }
    if len(resp.Content) == 0 {
        t.Error("response missing content")
    }
    if resp.Usage.InputTokens == 0 {
        t.Error("response missing input token count")
    }
}
```

#### 4. Run Existing Tests

Ensure all existing tests pass:

```bash
go test ./llm/oai/... ./models/... ./server/...
```

### Manual Testing Checklist

- [x] API endpoint responds to requests
- [x] Model returns valid completions
- [x] Token usage is reported correctly
- [ ] Model appears in Shelley UI model dropdown
- [ ] Full conversation works through web UI
- [ ] Tool use (bash, patch, etc.) works correctly
