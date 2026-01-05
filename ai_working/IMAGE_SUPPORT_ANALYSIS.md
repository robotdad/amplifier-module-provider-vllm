# vLLM Image Support Analysis

**Date**: 2026-01-04  
**Status**: Deferred - Needs testing with real vLLM server  
**Context**: Part of ImageBlock vision support rollout across providers

## Background

As part of implementing ImageBlock vision support across Amplifier providers, we analyzed whether vLLM should be included in the initial rollout alongside Gemini, Anthropic, and OpenAI.

## vLLM API Characteristics

### OpenAI-Compatible Responses API

vLLM claims full OpenAI Responses API compatibility:
- Uses `AsyncOpenAI` SDK pointing to vLLM server
- Supports `/v1/responses` endpoint
- Compatible with Responses API features (reasoning, tools)

**Documentation claim**: "Our Chat API is compatible with OpenAI's Chat Completions API; you can use the official OpenAI Python client to interact with it. We support both Vision- and Audio-related parameters"

### Current Implementation Pattern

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
- Uses `_extract_text_from_content()` helper (lines 826-854)
- Flattens structured content to plain strings
- Does NOT use OpenAI Responses API content arrays format
- ImageBlocks would be silently dropped (like Ollama)

### Comparison to OpenAI Provider

**OpenAI provider** (after our changes):
```python
# Structured content with input_text and input_image types
content = [
    {"type": "input_text", "text": "..."},
    {"type": "input_image", "image_url": "data:image/jpeg;base64,..."}
]
openai_messages.append({"role": "user", "content": content})
```

**vLLM provider** (current):
```python
# Flattened to simple string
content = "extracted text only"
openai_messages.append({"role": "user", "content": content})
```

## The Key Question

**Does vLLM's Responses API support the same structured content format as OpenAI?**

### Evidence For (might work):
- ✅ Claims OpenAI-compatible Responses API
- ✅ Uses same OpenAI SDK
- ✅ Supports vision in Chat Completions API (documented)
- ✅ Could theoretically accept same `input_image` format as OpenAI

### Evidence Against (might not work):
- ❌ Current code flattens to strings (not using structured content)
- ❌ No evidence of Responses API supporting vision (vs Chat Completions API)
- ❌ Would need testing with real vLLM server + vision model
- ❌ Vision docs reference Chat Completions API, not Responses API

## Implementation Options

### Option A: Apply OpenAI Pattern (Optimistic)

**Assumption**: vLLM Responses API supports same structured content as OpenAI

**Changes needed**:
1. Stop flattening user message content to strings
2. Apply same ImageBlock → input_image conversion as OpenAI:
   ```python
   elif role == "user":
       if isinstance(content, list):
           content_items = []
           for block in content:
               if block.get("type") == "text":
                   content_items.append({"type": "input_text", "text": block.get("text")})
               elif block.get("type") == "image":
                   source = block.get("source", {})
                   if source.get("type") == "base64":
                       media_type = source.get("media_type", "image/jpeg")
                       data = source.get("data")
                       content_items.append({
                           "type": "input_image",
                           "image_url": f"data:{media_type};base64,{data}"
                       })
           openai_messages.append({"role": "user", "content": content_items})
   ```

**Risk**: Might break vLLM if it doesn't support structured content arrays in Responses API

### Option B: Defer Until Tested

**Safer approach**: Test first with real vLLM server before implementing

**Would need**:
1. Running vLLM server with vision model (e.g., llava, Phi-3.5-vision)
2. Test structured content format acceptance
3. Verify Responses API vs Chat Completions API differences

## Model Support Considerations

**Vision-capable models for vLLM**:
- llava models (7b, 13b, 34b)
- Phi-3.5-vision-instruct
- Qwen-VL variants
- Other HuggingFace vision models

**Current default**: Unknown (user-configured)

**Unlike Ollama**, vLLM users explicitly configure which model they're serving, so model detection is less of an issue.

## Recommendation

**Defer vLLM image support** because:

1. ❌ **Uncertain API support** - Not clear if Responses API supports vision like Chat Completions API does
2. ❌ **Current code pattern** - Uses string content, not structured arrays
3. ❌ **Needs real testing** - Can't verify without running vLLM server with vision model
4. ❌ **Lower priority** - Self-hosted use case, fewer users than cloud APIs
5. ⚠️ **Might be easy** - Could be as simple as applying OpenAI pattern IF format compatible

**However**: vLLM is more promising than Ollama because:
- ✅ Claims full Responses API compatibility
- ✅ Uses OpenAI SDK (same as our OpenAI provider)
- ✅ Could theoretically support same structured content format

## Future Implementation Path

**Phase 1: Test API compatibility**
1. Set up vLLM server with vision model (llava or Phi-3.5-vision)
2. Test if Responses API accepts structured content:
   ```python
   content = [
       {"type": "input_text", "text": "What's in this?"},
       {"type": "input_image", "image_url": "data:image/jpeg;base64,..."}
   ]
   ```
3. If YES → proceed to Phase 2
4. If NO → document limitation and wait for vLLM support

**Phase 2: Apply OpenAI pattern** (if Phase 1 succeeds)
1. Modify `_convert_messages()` to stop flattening user content
2. Add ImageBlock → input_image conversion (same as OpenAI)
3. Test with various vision models
4. Add comprehensive test suite

**Phase 3: Handle edge cases**
- What if vLLM server is running text-only model but receives images?
- Error handling for unsupported models
- Documentation about vision model requirements

## Comparison Summary

| Aspect | Ollama | vLLM |
|--------|--------|------|
| API Format | Message-level `images` array | Claims OpenAI Responses API compatible |
| Current Code | Flattens to strings | Flattens to strings |
| SDK Used | ollama-python | openai (AsyncOpenAI) |
| Implementation | Different pattern needed | Might work with OpenAI pattern |
| Model Variance | High (most text-only) | User-configured (explicit) |
| Priority | Low (local, text-focused) | Medium (could be easy if compatible) |
| Recommendation | Skip | Defer until tested |

## References

- [vLLM Multimodal Inputs Docs](https://docs.vllm.ai/en/stable/features/multimodal_inputs/)
- [vLLM OpenAI-Compatible Server Docs](https://docs.vllm.ai/en/stable/serving/openai_compatible_server/)
- vLLM provider code: `amplifier_module_provider_vllm/__init__.py:856-1071`
- OpenAI provider reference: `amplifier-module-provider-openai/__init__.py:1098-1131` (our updated version)
