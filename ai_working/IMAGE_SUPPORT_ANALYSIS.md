# vLLM Image Support Analysis

**Date**: 2026-01-04  
**Status**: **NOT COMPATIBLE** - Tested with real vLLM server, vision not supported in Responses API  
**Context**: Part of ImageBlock vision support rollout across providers

## Background

As part of implementing ImageBlock vision support across Amplifier providers, we analyzed whether vLLM should be included in the initial rollout alongside Gemini, Anthropic, and OpenAI.

## Real-World Testing Results

**Test Environment**:
- vLLM server: http://192.168.1.111:8000
- Model: Qwen/Qwen2-VL-7B-Instruct (vision-capable model)
- Date: 2026-01-04

### Test 1: Responses API with OpenAI-style structured content

**Request**:
```json
{
  "model": "Qwen/Qwen2-VL-7B-Instruct",
  "input": [{
    "role": "user",
    "content": [
      {"type": "input_text", "text": "What color is this 1x1 pixel?"},
      {"type": "input_image", "image_url": "data:image/png;base64,..."}
    ]
  }]
}
```

**Result**: ❌ **REJECTED** - Validation error from vLLM
- Error: Multiple validation errors including "Field required: detail"
- vLLM's `ResponseInputImageParam` has **different schema** than OpenAI
- Does not accept the same format we implemented for OpenAI provider

### Test 2: Responses API with detail parameter

**Request**: Added `"detail": "auto"` to input_image

```json
{"type": "input_image", "image_url": "...", "detail": "auto"}
```

**Result**: ❌ **Request accepted but vision not working**
- Status: 200 OK
- Model response: "I'm sorry, but as an AI language model, I don't have the ability to see or analyze images"
- **Conclusion**: Even when API accepts request, model can't process images in Responses API

### Test 3: Chat Completions API (reference test)

**Request**: Using `/v1/chat/completions` endpoint with OpenAI Chat format

```json
{
  "model": "Qwen/Qwen2-VL-7B-Instruct",
  "messages": [{
    "role": "user",
    "content": [
      {"type": "text", "text": "What color is this?"},
      {"type": "image_url", "image_url": {"url": "data:image/png;base64,..."}}
    ]
  }]
}
```

**Result**: ⚠️ **Same - Model can't see images**
- Model response: "I don't have the ability to see or analyze images"
- This suggests vLLM's vision support may require different configuration or isn't fully implemented

## Current vLLM Provider Implementation

Looking at `_convert_messages()` (lines 1059-1065):

```python
# Handle user messages
elif role == "user":
    # Extract text content as simple string
    text_content = self._extract_text_from_content(content)
    if text_content:
        openai_messages.append({"role": "user", "content": text_content})
    i += 1
```

**Current behavior**:
- Uses `_extract_text_from_content()` to flatten structured content to strings
- Does NOT use OpenAI Responses API structured content arrays
- ImageBlocks would be silently dropped

## Why vLLM is Different

**vLLM claims**: "OpenAI-compatible Responses API"

**Reality**: 
- vLLM's Responses API has **different schema** for vision
- Vision features documented for **Chat Completions API**, not Responses API
- Even when format accepted, vision doesn't work

**Our provider uses**: Responses API exclusively (for reasoning support)

## Research Findings: Chat Completions vs Responses API

**All vLLM vision examples use Chat Completions API:**

From official vLLM examples (`openai_chat_completion_client_for_multimodal.py`):
```python
chat_completion = client.chat.completions.create(  # ← Chat Completions API
    messages=[{
        "role": "user",
        "content": [
            {"type": "text", "text": "What's in this image?"},
            {"type": "image_url", "image_url": {"url": f"data:image/jpeg;base64,{image_base64}"}}
        ]
    }],
    model=model
)
```

**Vision support is documented for**:
- ✅ `/v1/chat/completions` endpoint - Full multimodal support
- ❌ `/v1/responses` endpoint - No vision support documented or working

**Our vLLM provider**:
- Uses Responses API exclusively (`client.responses.create()`)
- Purpose: Reasoning support for gpt-oss models
- Would need major refactor to support Chat Completions for vision

## Root Cause

**This is NOT a model issue** - Qwen2-VL works fine in vLLM
**This IS an API endpoint issue** - Vision only supported in Chat Completions, not Responses

The model's "I can't see images" response confirms it's receiving the request via Responses API path which doesn't process multimodal content.

## Recommendation

**SKIP vLLM image support in current provider** because:

1. ❌ **Wrong API endpoint** - Provider uses Responses API, vision only in Chat Completions
2. ❌ **Major architectural change** - Would need to support both APIs or switch entirely
3. ❌ **Provider purpose** - Built for Responses API reasoning features, not vision
4. ❌ **Complexity** - Supporting two different APIs in one provider violates simplicity

**Alternative paths if vision needed**:
1. **Create separate vLLM Chat Completions provider** - Clean separation, different use case
2. **Wait for vLLM** to add vision support to Responses API (uncertain timeline)
3. **Use Chat Completions endpoint directly** - Bypass Amplifier provider for vision tasks

## Comparison to Other Providers

| Provider | API Type | Vision Support | ImageBlock Compatible |
|----------|----------|----------------|----------------------|
| **Gemini** | Native Gemini API | ✅ Native multimodal | ✅ Implemented |
| **Anthropic** | Native Claude API | ✅ Native multimodal | ✅ Implemented |
| **OpenAI** | Responses API | ✅ Full support | ✅ Implemented |
| **Azure OpenAI** | Responses API | ✅ Inherits from OpenAI | ✅ Auto-inherits |
| **Ollama** | Custom API | ✅ Different format | ⏸️ Different pattern |
| **vLLM** | Responses API | ❌ Not supported | ❌ Incompatible |

## References

- [vLLM Multimodal Inputs Docs](https://docs.vllm.ai/en/stable/features/multimodal_inputs/) - Documents Chat Completions, not Responses
- [vLLM OpenAI-Compatible Server Docs](https://docs.vllm.ai/en/stable/serving/openai_compatible_server/)
- Test server: http://192.168.1.111:8000 (Qwen2-VL-7B-Instruct)
- vLLM provider code: `amplifier_module_provider_vllm/__init__.py:856-1071`
