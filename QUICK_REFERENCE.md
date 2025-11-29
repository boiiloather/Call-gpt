# Call GPT - Quick Reference Card

## 🎯 Elevator Pitch
Real-time voice AI phone system using GPT-4, Deepgram STT/TTS, and Twilio Media Streams. Enables natural phone conversations with ~1s latency, interruption support, and function calling.

## 🔄 Data Flow (30-second explanation)
```
Phone → Twilio → WebSocket → Deepgram STT → GPT-4 → Deepgram TTS → Twilio → Phone
```

## 🏗️ Architecture
- **Pattern**: Event-driven with EventEmitters
- **Communication**: WebSocket for real-time bidirectional audio
- **Services**: 4 main services (GPT, Stream, Transcription, TTS)

## 🧩 Key Components

| Component | Purpose | Key Tech |
|-----------|---------|----------|
| **app.js** | Main entry, WebSocket handling | Express, express-ws |
| **GptService** | Conversation & function calling | OpenAI GPT-4 |
| **StreamService** | Audio buffering & ordering | WebSocket |
| **TranscriptionService** | Speech-to-text | Deepgram |
| **TTS Service** | Text-to-speech | Deepgram |
| **Functions** | External API calls | Custom modules |

## ⚡ Latency Optimizations
1. **Streaming**: GPT tokens processed incrementally
2. **Chunked TTS**: Split at `•` markers, parallel processing
3. **WebSocket**: Direct connection, no HTTP overhead
4. **Real-time STT**: Interim results for interruption detection

## 🎤 Interruption Mechanism
- Detects user speech while audio playing
- Checks `marks` array (active audio)
- Sends `clear` event to Twilio
- Stops current playback immediately

## 🔧 Function Calling Flow
1. GPT decides to call function → streams `tool_calls`
2. Collect function name + args from stream
3. Emit pre-configured "say" message
4. Execute function
5. Add result to context as `role: 'function'`
6. Recursively call GPT again with function data

## 📊 Key Metrics
- **Response Time**: ~1 second
- **Audio Format**: μ-law (G.711), 8kHz
- **Transcription**: Real-time with interim + final results
- **Context**: Full conversation history maintained

## 🎓 Top 5 Interview Points
1. **Event-driven architecture** enables loose coupling
2. **Streaming at every level** minimizes latency
3. **Chunked processing** with `•` markers for natural pauses
4. **Function calling** allows dynamic external API integration
5. **Interruption handling** creates natural conversation flow

## 🔑 Technical Terms
- **TwiML**: Twilio Markup Language (XML for call control)
- **Media Streams**: Twilio's WebSocket-based audio streaming
- **μ-law**: G.711 codec for telephony audio
- **speech_final**: Deepgram flag indicating natural pause
- **Marks**: UUID labels to track audio completion

## 💡 Common Questions
- **Why WebSocket?** Real-time bidirectional audio streaming
- **Why EventEmitters?** Loose coupling, easier testing
- **Why chunked TTS?** Start speaking before full response ready
- **How is context managed?** Array of message objects with roles
- **What if function fails?** Always return error message (never null)

---

*For detailed explanations, see INTERVIEW_GUIDE.md*

