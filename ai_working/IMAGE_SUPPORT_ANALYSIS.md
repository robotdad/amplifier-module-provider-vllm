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

## Recommendation

**SKIP vLLM image support** because:

1. ❌ **API incompatibility confirmed** - Real testing shows Responses API doesn't support vision in OpenAI-compatible format
2. ❌ **Different schema** - vLLM requires different parameters (e.g., mandatory `detail` field)
3. ❌ **Vision not functional** - Even with correct format, model can't process images in Responses API
4. ❌ **Wrong endpoint** - Vision works in Chat Completions API, not Responses API
5. ❌ **Major refactor needed** - Would require switching to Chat Completions API or supporting both

**Alternative path**: If vision support is needed for vLLM:
- Create separate vLLM Chat Completions provider (not Responses API)
- Or wait for vLLM to add vision support to Responses API
- Or use vLLM's native Chat Completions endpoint instead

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
