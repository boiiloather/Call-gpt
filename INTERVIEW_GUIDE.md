# Call GPT - Interview Preparation Guide

## 📋 Project Overview

**Call GPT** is a real-time voice AI application that enables phone conversations with ChatGPT. It combines multiple services to create a low-latency, interruptible voice assistant that can handle natural conversations and execute function calls.

### Key Features:
- **Low Latency**: ~1 second response time using streaming
- **Interruptible**: Users can interrupt the assistant mid-sentence
- **Context-Aware**: Maintains conversation history with GPT
- **Function Calling**: GPT can call external functions (check inventory, place orders, transfer calls)

---

## 🏗️ Architecture Overview

### High-Level Architecture Pattern
The application follows an **Event-Driven Architecture** using Node.js EventEmitters for loose coupling between services.

### Technology Stack:
- **Backend**: Node.js with Express
- **WebSocket**: express-ws for real-time bidirectional communication
- **Voice Platform**: Twilio Media Streams (WebSocket-based audio streaming)
- **Speech-to-Text**: Deepgram (real-time transcription)
- **AI/LLM**: OpenAI GPT-4 (conversation and function calling)
- **Text-to-Speech**: Deepgram (voice synthesis)

---

## 🔄 Data Flow & Application Workflow

```
Phone Call → Twilio → WebSocket Connection → App
                                              ↓
                                    [Stream Service]
                                              ↓
                                    [Transcription Service]
                                    (Deepgram STT)
                                              ↓
                                    [GPT Service]
                                    (OpenAI GPT-4)
                                              ↓
                                    [TTS Service]
                                    (Deepgram TTS)
                                              ↓
                                    [Stream Service]
                                              ↓
                                    Twilio → Phone Call
```

### Detailed Flow:

1. **Incoming Call** (`/incoming` endpoint)
   - Twilio sends POST request when call is received
   - App responds with TwiML containing WebSocket URL
   - Twilio connects to `/connection` WebSocket endpoint

2. **WebSocket Connection** (`/connection` endpoint)
   - Creates service instances: GPT, Stream, Transcription, TTS
   - Handles three event types from Twilio:
     - `start`: Initializes stream with streamSid and callSid
     - `media`: Audio chunks (base64 encoded μ-law audio)
     - `mark`: Confirmation that audio was played
     - `stop`: Call ended

3. **Speech-to-Text Pipeline**
   - Audio chunks sent to Deepgram via WebSocket
   - Deepgram streams back transcriptions (interim + final)
   - `speech_final=true` indicates natural pause → emit transcription
   - `UtteranceEnd` as fallback if speech_final not received

4. **GPT Processing**
   - User transcription sent to OpenAI GPT-4
   - GPT streams response tokens
   - Response split at `•` markers for chunked TTS
   - If GPT wants to call function → execute function → re-query GPT

5. **Text-to-Speech Pipeline**
   - Each chunk sent to Deepgram TTS API
   - Returns base64 audio (μ-law, 8kHz)
   - Emitted to Stream Service

6. **Audio Streaming Back**
   - Stream Service buffers audio chunks by index
   - Sends audio in order to Twilio via WebSocket
   - Uses marks to track when audio completes

---

## 🧩 Core Components

### 1. **app.js** - Main Application Entry Point

**Responsibilities:**
- Sets up Express server with WebSocket support
- Defines `/incoming` endpoint (Twilio webhook)
- Defines `/connection` WebSocket endpoint
- Orchestrates service initialization and event handling

**Key Patterns:**
- Event-driven communication between services
- WebSocket message routing based on event type

**Interview Points:**
- Why WebSocket? Real-time bidirectional audio streaming
- How does interruption work? Checks for marks (active audio) when utterance detected

---

### 2. **GptService** (`services/gpt-service.js`)

**Responsibilities:**
- Manages conversation context (userContext array)
- Streams GPT-4 completions
- Handles function calling workflow
- Splits responses at `•` markers for chunked TTS

**Key Methods:**
- `completion(text, interactionCount)`: Main method that sends user input to GPT
- `validateFunctionArgs(args)`: Parses function arguments (handles edge cases)
- `updateUserContext(name, role, text)`: Maintains conversation history

**Function Calling Flow:**
1. GPT decides to call function → returns `tool_calls` in stream
2. Collect function name and arguments from stream chunks
3. When `finish_reason === 'tool_calls'`:
   - Emit pre-configured "say" message to user
   - Execute function with validated arguments
   - Add function result to context as `role: 'function'`
   - Recursively call `completion()` again with function result

**Interview Points:**
- Why streaming? Lower latency - start TTS before full response
- Why `•` markers? Natural pause points for chunking
- How is context managed? Array of message objects with role, content, name
- What happens if function fails? Function should always return something (even error message)

---

### 3. **StreamService** (`services/stream-service.js`)

**Responsibilities:**
- Manages audio buffering and ordering
- Sends audio to Twilio via WebSocket
- Tracks audio completion with marks

**Key Features:**
- **Ordered Audio Delivery**: Uses `expectedAudioIndex` to ensure sequential playback
- **Buffering**: Stores out-of-order audio chunks in `audioBuffer` object
- **Marks**: UUID labels sent with audio to track completion

**Interview Points:**
- Why buffering? TTS chunks may arrive out of order
- How does ordering work? Index-based with expected sequence tracking
- What are marks? UUIDs that Twilio returns when audio finishes playing

---

### 4. **TranscriptionService** (`services/transcription-service.js`)

**Responsibilities:**
- Connects to Deepgram WebSocket for real-time transcription
- Processes interim and final transcriptions
- Detects natural speech pauses

**Key Logic:**
- `is_final=true`: Accurate transcription chunk → add to `finalResult`
- `speech_final=true`: Natural pause detected → emit full transcription
- `UtteranceEnd`: Fallback if speech_final not received
- `utterance` event: Emitted for interim results (used for interruption detection)

**Interview Points:**
- Why two events (`transcription` vs `utterance`)? 
  - `utterance`: Interim results for interruption detection
  - `transcription`: Final accurate text for GPT
- How does pause detection work? `speech_final` flag from Deepgram
- Audio format? μ-law (G.711), 8kHz sample rate (telephony standard)

---

### 5. **TextToSpeechService** (`services/tts-service.js`)

**Responsibilities:**
- Converts text chunks to speech using Deepgram TTS API
- Returns base64 encoded audio

**Key Features:**
- Processes partial responses (chunks split at `•`)
- Returns μ-law audio compatible with Twilio

**Interview Points:**
- Why chunked TTS? Start speaking before full response ready
- Audio format? μ-law, 8kHz (matches telephony requirements)

---

### 6. **RecordingService** (`services/recording-service.js`)

**Responsibilities:**
- Optionally records phone calls for quality assurance
- Uses Twilio Recording API

**Key Features:**
- Only enabled if `RECORDING_ENABLED='true'` in environment
- Creates dual-channel recording (both sides of conversation)
- Announces recording to caller before starting

**Interview Points:**
- Why optional? Privacy/legal compliance (some regions require consent)
- Dual channel? Records both caller and assistant audio separately

---

### 7. **TransferCall Function** (`functions/transferCall.js`)

**Responsibilities:**
- Transfers call to human agent when requested
- Uses Twilio API to update call with new TwiML

**How it works:**
- GPT decides to transfer based on user request
- Function updates the active call with new TwiML containing `<Dial>` verb
- Twilio connects call to specified phone number
- Returns success/failure message to GPT for user communication

**Interview Points:**
- Why TwiML update? Allows dynamic call routing mid-conversation
- Error handling: Returns message to GPT even on failure

---

### 6. **Function System** (`functions/` directory)

**Architecture:**
- `function-manifest.js`: JSON schema defining available functions
- Individual function files: Actual implementation

**Function Manifest Structure:**
```javascript
{
  type: 'function',
  function: {
    name: 'checkInventory',
    say: 'Let me check...',  // Pre-function message
    description: '...',      // GPT uses this to decide when to call
    parameters: {...},       // JSON schema for arguments
    returns: {...}          // Expected return format
  }
}
```

**Function Execution:**
1. GPT analyzes conversation and decides to call function
2. GPT provides function name and arguments (validated against schema)
3. App executes function synchronously
4. Function result added to context
5. GPT generates new response with function data

**Available Functions:**
- `checkInventory`: Check stock levels
- `checkPrice`: Get product pricing
- `placeOrder`: Process orders
- `transferCall`: Transfer to human agent (uses Twilio API to update call with new TwiML)

**Interview Points:**
- Why JSON schema? GPT needs to understand function signatures
- Why `say` field? User feedback before potentially slow operations
- Why must functions return values? GPT gets confused with null/undefined
- How are functions discovered? Dynamic require based on manifest

---

## 🎯 Key Design Patterns & Concepts

### 1. **Event-Driven Architecture**
- Services communicate via EventEmitter
- Loose coupling: services don't directly call each other
- Example: `transcriptionService.on('transcription', ...)` → `gptService.completion()`

### 2. **Streaming for Low Latency**
- GPT streams tokens (not waiting for full response)
- TTS processes chunks as they arrive
- Audio sent incrementally to Twilio

### 3. **Interruption Handling**
- Checks `marks` array (active audio) when utterance detected
- Sends `clear` event to Twilio to stop current audio
- Allows natural conversation flow

### 4. **Context Management**
- Maintains full conversation history in `userContext`
- Includes system prompts, user messages, assistant responses, function results
- Enables GPT to maintain conversation coherence

### 5. **Error Handling**
- Function argument validation (handles double JSON)
- Try-catch blocks in async operations
- Graceful degradation (empty utterances filtered)

---

## 🔍 Common Interview Questions & Answers

### Q1: "Walk me through how this application works from when a call comes in."

**Answer:**
"When a call comes in, Twilio sends a POST request to our `/incoming` endpoint. We respond with TwiML that tells Twilio to connect a WebSocket stream to our `/connection` endpoint. Once connected, we initialize four services: GPT Service, Stream Service, Transcription Service, and TTS Service.

Audio from the phone call flows through Twilio as base64-encoded μ-law audio chunks. We send these to Deepgram for real-time transcription. When Deepgram detects a natural pause (`speech_final=true`), we emit the transcription to GPT Service.

GPT Service streams the response back, splitting it at `•` markers for chunked processing. Each chunk goes to TTS Service, which converts it to audio and sends it back through Stream Service to Twilio, which plays it to the caller.

If GPT decides to call a function (like checking inventory), we execute it, add the result to the conversation context, and ask GPT to generate a new response with that information."

---

### Q2: "How do you achieve low latency?"

**Answer:**
"We use streaming at multiple levels:
1. **GPT Streaming**: We don't wait for the complete response. As tokens arrive, we process them immediately.
2. **Chunked TTS**: We split GPT responses at natural pause markers (`•`) and send chunks to TTS in parallel, so the first chunk can start playing while later chunks are still being generated.
3. **Real-time Transcription**: Deepgram provides interim results, so we can detect interruptions quickly.
4. **WebSocket**: Direct bidirectional connection eliminates HTTP overhead.

This typically gives us ~1 second response time from when the user stops speaking."

---

### Q3: "How does interruption work?"

**Answer:**
"When a user speaks while the assistant is talking, Deepgram's Transcription Service emits an `utterance` event with interim transcription. We check if there are active audio marks (meaning audio is currently playing). If marks exist and the utterance has meaningful content (length > 5), we send a `clear` event to Twilio's WebSocket, which stops the current audio playback. This allows the user to interrupt naturally, just like in a human conversation."

---

### Q4: "Explain the function calling mechanism."

**Answer:**
"Function calling uses OpenAI's tools API. We define functions in `function-manifest.js` with JSON schemas describing their parameters and return types. When we call GPT, we pass this manifest as the `tools` parameter.

GPT analyzes the conversation and decides if it needs to call a function. If so, it streams back `tool_calls` with the function name and arguments. We collect these from the stream chunks, validate the arguments, and execute the actual function from our `/functions` directory.

Before executing, we emit a pre-configured message (the `say` field) to inform the user. After execution, we add the function result to the conversation context with `role: 'function'` and recursively call GPT again to generate a response incorporating that data."

---

### Q5: "Why use EventEmitters instead of direct function calls?"

**Answer:**
"EventEmitters provide loose coupling and make the architecture more maintainable. Each service is independent and doesn't need to know about other services directly. This makes it easier to:
- Add new services without modifying existing ones
- Test services in isolation
- Handle asynchronous operations naturally
- Support multiple listeners for the same event

For example, if we wanted to add logging, we could just listen to the `transcription` event without modifying TranscriptionService."

---

### Q6: "How do you handle audio ordering if chunks arrive out of order?"

**Answer:**
"StreamService maintains an `expectedAudioIndex` counter and an `audioBuffer` object. When audio arrives:
- If the index matches `expectedAudioIndex`, we send it immediately and increment the counter
- If it's out of order, we store it in `audioBuffer[index]`
- After sending, we check if the next expected chunk is in the buffer and send it, continuing until we hit a gap

This ensures sequential playback even if TTS chunks complete in different orders."

---

### Q7: "What's the purpose of the `•` markers in GPT responses?"

**Answer:**
"The `•` markers indicate natural pause points where we can split the response for chunked TTS processing. GPT is instructed to add these every 5-10 words at natural pauses. When we see a `•`, we:
1. Emit the current chunk to TTS
2. Start processing the next chunk
3. This allows the first part of the response to start playing while the rest is still being generated

This significantly reduces perceived latency compared to waiting for the entire response."

---

### Q8: "How is conversation context maintained?"

**Answer:**
"GPT Service maintains a `userContext` array that stores the entire conversation history. Each entry has:
- `role`: 'system', 'user', 'assistant', or 'function'
- `content`: The actual message
- `name`: For function calls, the function name

This array grows throughout the conversation, allowing GPT to:
- Remember previous exchanges
- Reference earlier context
- Maintain coherent multi-turn conversations

We also add system messages like the callSid for function calls that need it."

---

### Q9: "What happens if a function call fails or takes too long?"

**Answer:**
"Functions should always return a value, even on failure. If a function fails, it should return a JSON string explaining the error, which GPT can then communicate to the user. This prevents GPT from repeatedly trying to call the function expecting a result.

For long-running operations, the `say` field in the function manifest allows us to inform the user that we're processing their request, improving perceived responsiveness."

---

### Q10: "Why μ-law audio format?"

**Answer:**
"μ-law (G.711) is the standard telephony audio codec. Twilio Media Streams use this format, and it's optimized for voice quality over phone networks. We use 8kHz sample rate, which is standard for telephony (landlines use 8kHz). This ensures compatibility and optimal quality for phone conversations."

---

### Q11: "How does call transfer work?"

**Answer:**
"When GPT determines a user wants to speak to a human agent, it calls the `transferCall` function. This function uses the Twilio API to update the active call's TwiML with a `<Dial>` verb pointing to a configured phone number. Twilio then connects the call to that number, effectively transferring it. The function returns a success or failure message that GPT can communicate to the user before the transfer completes."

---

### Q12: "How is call recording implemented?"

**Answer:**
"Recording is optional and controlled by the `RECORDING_ENABLED` environment variable. When enabled, the RecordingService uses Twilio's Recording API to create a dual-channel recording of the call. This records both sides of the conversation separately, which is useful for quality assurance and training. We announce the recording to the caller before starting, which is important for legal compliance in many jurisdictions."

---

## 🛠️ Technical Deep Dives

### WebSocket Message Types (Twilio → App)
- `start`: Initial connection with streamSid and callSid
- `media`: Audio chunks (base64 μ-law)
- `mark`: Confirmation audio finished playing
- `stop`: Stream ended

### WebSocket Message Types (App → Twilio)
- `media`: Audio to play (base64 μ-law)
- `mark`: Request to track when audio finishes
- `clear`: Stop current audio playback

### GPT Response Handling
- **Content chunks**: Text tokens for TTS
- **Tool calls**: Function execution requests
- **Finish reasons**: `stop` (normal), `tool_calls` (function needed)

### Deepgram Transcription States
- `is_final=false`: Interim/partial transcription
- `is_final=true, speech_final=false`: Accurate but speaker still talking
- `is_final=true, speech_final=true`: Accurate and natural pause detected
- `UtteranceEnd`: Speaker stopped (fallback if speech_final missed)

---

## 📊 Performance Considerations

1. **Streaming**: Reduces latency by processing incrementally
2. **Chunked TTS**: Parallel processing of response chunks
3. **Buffering**: Handles network variability
4. **Connection Reuse**: WebSocket maintains persistent connection
5. **Context Management**: Array grows over time (consider token limits)

---

## 🔒 Security & Best Practices

1. **Environment Variables**: API keys stored in `.env`, not committed
2. **Input Validation**: Function arguments validated before execution
3. **Error Handling**: Try-catch blocks prevent crashes
4. **Graceful Degradation**: Filters empty utterances
5. **Function Isolation**: Functions are separate modules

---

## 🎓 Key Takeaways for Interviews

1. **Architecture**: Event-driven, microservices-like with EventEmitters
2. **Latency Optimization**: Streaming at every level (GPT, TTS, audio)
3. **Real-time Communication**: WebSocket for bidirectional audio
4. **AI Integration**: GPT-4 with function calling for dynamic behavior
5. **User Experience**: Interruption handling for natural conversations
6. **Scalability**: Services are decoupled and can be scaled independently

---

## 💡 Potential Improvements to Discuss

1. **Rate Limiting**: Prevent abuse of API endpoints
2. **Context Window Management**: Implement context summarization for long calls
3. **Error Recovery**: Retry logic for failed API calls
4. **Monitoring**: Add metrics for latency, error rates
5. **Caching**: Cache function results for repeated queries
6. **Multi-language Support**: Detect and handle different languages

---

This guide covers the essential aspects of the Call GPT application. Use it to prepare for technical interviews focusing on real-time systems, AI integration, WebSocket communication, and event-driven architectures.

