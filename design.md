# Design Document: JanMitra AI

## Overview

JanMitra AI is a voice-first AI system designed for the AI for Bharat hackathon to provide Indian communities with access to market information, government schemes, financial assistance, medical expenses, news, and general knowledge through natural language voice interactions in local languages. The system operates entirely through voice calls, making it accessible to users with basic phones and limited internet connectivity.

The architecture leverages a serverless approach using AWS Lambda, FastAPI for high-performance API handling, Amazon Bedrock for AI capabilities, and open-source speech processing libraries optimized for Indian languages and low bandwidth scenarios.

## Technology Stack

- **Backend Framework**: Python + FastAPI
- **Serverless Computing**: AWS Lambda
- **AI/LLM Engine**: Amazon Bedrock
- **Speech-to-Text**: speech_recognition library / Whisper
- **Text-to-Speech**: gTTS (Google Text-to-Speech)
- **AWS Integration**: boto3 (AWS SDK)
- **Audio Processing**: pydub, librosa
- **Telephony**: Twilio Voice API
- **Storage**: AWS S3 for audio files

## Architecture

The system follows a serverless architecture optimized for the hackathon requirements:

```mermaid
graph TB
    User[User with Basic Phone] --> Twilio[Twilio Voice API]
    Twilio --> Lambda[AWS Lambda Function]
    Lambda --> FastAPI[FastAPI Application]
    
    FastAPI --> STT[Speech-to-Text]
    FastAPI --> Bedrock[Amazon Bedrock LLM]
    FastAPI --> TTS[gTTS Text-to-Speech]
    FastAPI --> S3[AWS S3 Storage]
    
    STT --> Whisper[Whisper/speech_recognition]
    Bedrock --> Claude[Claude/Llama Models]
    TTS --> gTTS_Service[Google TTS Service]
    
    FastAPI --> APIs[External APIs]
    APIs --> Market[Market Price APIs]
    APIs --> Gov[Government Scheme APIs]
    APIs --> News[News APIs]
```

### Core Components

1. **Twilio Voice Gateway**: Handles incoming voice calls and audio streaming
2. **AWS Lambda**: Serverless compute for processing voice requests
3. **FastAPI Application**: High-performance async API framework
4. **Speech Processing Pipeline**: speech_recognition/Whisper for STT, gTTS for TTS
5. **Amazon Bedrock**: AI engine for natural language understanding and generation
6. **AWS S3**: Storage for audio files and cached data
7. **External APIs**: Integration with market, government, and news data sources

## Components and Interfaces

### Twilio Voice Gateway

**Purpose**: Handle incoming voice calls and manage audio streams

**Key Interfaces**:
- `CallHandler`: Manages call lifecycle (accept, maintain, terminate)
- `AudioStreamer`: Handles real-time audio streaming to/from Lambda functions
- `WebhookManager`: Processes Twilio webhooks for call events

**Implementation Approach**:
- Use Twilio Voice API for cloud telephony
- Configure webhooks to trigger AWS Lambda functions
- Handle call routing and audio streaming
- Support multiple concurrent calls

### AWS Lambda Functions

**Purpose**: Serverless compute for processing voice requests

**Key Functions**:
- `voice_handler`: Main Lambda function triggered by Twilio webhooks
- `speech_processor`: Handles speech-to-text conversion
- `ai_processor`: Manages Amazon Bedrock interactions
- `response_generator`: Coordinates TTS and response delivery

**Implementation Approach**:
- Deploy FastAPI application on AWS Lambda using Mangum adapter
- Use environment variables for configuration
- Implement proper error handling and logging
- Optimize cold start performance

### Speech-to-Text Service

**Purpose**: Convert user voice input to text in local languages

**Key Interfaces**:
- `SpeechRecognizer`: Main interface using speech_recognition library
- `WhisperProcessor`: Alternative processor using OpenAI Whisper
- `LanguageDetector`: Automatically detect user's spoken language
- `AudioProcessor`: Handle audio preprocessing and noise reduction

**Implementation Approach**:
- Primary: speech_recognition library with Google Speech Recognition
- Fallback: OpenAI Whisper for offline processing
- Support for Hindi, Kannada, Tamil, Telugu, Bengali
- Audio format conversion and noise reduction

### Amazon Bedrock AI Engine

**Purpose**: Process user queries and generate contextual responses in local languages

**Key Interfaces**:
- `BedrockClient`: boto3 client for Amazon Bedrock
- `QueryProcessor`: Parse and understand user intents
- `ResponseGenerator`: Generate appropriate responses based on context
- `ContextManager`: Maintain conversation context across interactions

**Implementation Approach**:
- Use Amazon Bedrock with Claude or Llama models
- Custom prompts for Indian language understanding
- Context-aware response generation
- Integration with external APIs for real-time data

### Text-to-Speech Service

**Purpose**: Convert AI responses to natural-sounding speech in local languages

**Key Interfaces**:
- `GTTSProcessor`: Main interface using Google Text-to-Speech
- `VoiceSelector`: Choose appropriate voice based on user language
- `AudioOptimizer`: Optimize audio quality for low bandwidth connections

**Implementation Approach**:
- Use gTTS (Google Text-to-Speech) for multi-language support
- Support for Indian languages with natural pronunciation
- Audio compression optimization for bandwidth constraints
- Caching of common responses

### AWS S3 Storage

**Purpose**: Store audio files and cached data

**Key Interfaces**:
- `AudioStorage`: Store and retrieve audio files
- `CacheManager`: Handle cached responses and data
- `FileManager`: Manage temporary files and cleanup

**Implementation Approach**:
- Store processed audio files in S3 buckets
- Implement lifecycle policies for automatic cleanup
- Use S3 presigned URLs for secure audio access
- Cache frequently requested responses

### External API Integration

**Purpose**: Connect with external APIs for real-time data

**Key Interfaces**:
- `MarketDataClient`: Fetch current agricultural market prices
- `SchemeDataClient`: Access government scheme information
- `NewsClient`: Retrieve current news and updates
- `APIGateway`: Manage external API calls and rate limiting

**Implementation Approach**:
- Integration with eNAM (National Agriculture Market) APIs
- Government scheme databases through official APIs
- News APIs for current events
- Implement caching strategies for API rate limiting

## Data Models

### Call Session Model
```python
class CallSession:
    session_id: str
    user_phone: str
    language: str
    start_time: datetime
    end_time: Optional[datetime]
    conversation_context: List[ConversationTurn]
    status: SessionStatus
```

### Conversation Turn Model
```python
class ConversationTurn:
    turn_id: str
    user_input: str
    user_intent: str
    ai_response: str
    confidence_score: float
    processing_time: float
    timestamp: datetime
```

### Market Data Model
```python
class MarketPrice:
    product_name: str
    market_location: str
    price_per_unit: float
    unit_type: str
    date: date
    source: str
    trend: PriceTrend
```

### Government Scheme Model
```python
class GovernmentScheme:
    scheme_id: str
    name: str
    description: str
    eligibility_criteria: List[str]
    application_process: str
    required_documents: List[str]
    deadline: Optional[date]
    contact_info: ContactInfo
    language_variants: Dict[str, str]
```

### News Article Model
```python
class NewsArticle:
    article_id: str
    title: str
    summary: str
    source: str
    published_date: datetime
    category: str
    language: str
    relevance_score: float
```

## Correctness Properties

### Property 1: Language Consistency
**Validates: Requirements 2.1, 6.1**

For any call session, if a user speaks in language L, then all system responses must be in the same language L throughout the session.

```python
def test_language_consistency(call_session):
    user_language = detect_language(call_session.first_user_input)
    for response in call_session.system_responses:
        assert detect_language(response) == user_language
```

### Property 2: Response Time Bounds
**Validates: Requirements 11.1, 11.2**

For any user input, the system must begin processing within 1 second and provide a response within 5 seconds for simple queries.

```python
def test_response_time_bounds(user_input, query_complexity):
    start_time = time.now()
    processing_start = system.begin_processing(user_input)
    response = system.get_response(user_input)
    
    assert (processing_start - start_time) <= 1.0
    if query_complexity == "simple":
        assert (response.timestamp - start_time) <= 5.0
```

### Property 3: Speech Recognition Accuracy
**Validates: Requirements 2.1**

For supported languages (Hindi, Kannada, Tamil, Telugu, Bengali), speech recognition accuracy must be at least 85%.

```python
def test_speech_recognition_accuracy(audio_samples, expected_text):
    correct_recognitions = 0
    for audio, expected in zip(audio_samples, expected_text):
        recognized = speech_to_text(audio)
        if similarity(recognized, expected) >= 0.85:
            correct_recognitions += 1
    
    accuracy = correct_recognitions / len(audio_samples)
    assert accuracy >= 0.85
```

### Property 4: AWS Lambda Integration
**Validates: Requirements 9.1, 14.1**

All voice processing requests must be handled through AWS Lambda functions with proper FastAPI integration.

```python
def test_lambda_integration(voice_request):
    lambda_response = invoke_lambda_function(voice_request)
    
    assert lambda_response.status_code == 200
    assert "fastapi" in lambda_response.headers.get("server", "").lower()
    assert lambda_response.execution_time < 30  # Lambda timeout
```

### Property 5: Multi-Topic Query Handling
**Validates: Requirements 3.1-3.6, 13.1**

The system must correctly identify and respond to queries about market prices, government schemes, financial assistance, medical expenses, news, and general topics.

```python
def test_multi_topic_handling(queries_by_topic):
    for topic, queries in queries_by_topic.items():
        for query in queries:
            response = system.process_query(query)
            assert response.topic_classification == topic
            assert response.confidence_score >= 0.7
            assert len(response.answer) > 0
```

## Implementation Architecture

### FastAPI Application Structure

```python
# main.py - FastAPI application
from fastapi import FastAPI, Request
from mangum import Mangum
import boto3
from gtts import gTTS
import speech_recognition as sr

app = FastAPI(title="JanMitra AI Voice System")

# AWS clients
bedrock_client = boto3.client('bedrock-runtime')
s3_client = boto3.client('s3')

@app.post("/voice/webhook")
async def handle_voice_call(request: Request):
    # Process Twilio webhook
    # Handle speech-to-text
    # Process with Bedrock
    # Generate TTS response
    # Return TwiML response
    pass

# Lambda handler
handler = Mangum(app)
```

### Speech Processing Pipeline

```python
class SpeechProcessor:
    def __init__(self):
        self.recognizer = sr.Recognizer()
        self.supported_languages = {
            'hi': 'hi-IN',  # Hindi
            'kn': 'kn-IN',  # Kannada
            'ta': 'ta-IN',  # Tamil
            'te': 'te-IN',  # Telugu
            'bn': 'bn-IN'   # Bengali
        }
    
    def speech_to_text(self, audio_data, language='hi'):
        try:
            # Use speech_recognition library
            text = self.recognizer.recognize_google(
                audio_data, 
                language=self.supported_languages[language]
            )
            return text
        except sr.UnknownValueError:
            return None
    
    def text_to_speech(self, text, language='hi'):
        tts = gTTS(text=text, lang=language, slow=False)
        audio_buffer = BytesIO()
        tts.write_to_fp(audio_buffer)
        return audio_buffer.getvalue()
```

### Amazon Bedrock Integration

```python
class BedrockProcessor:
    def __init__(self):
        self.client = boto3.client('bedrock-runtime')
        self.model_id = "anthropic.claude-3-sonnet-20240229-v1:0"
    
    def process_query(self, text, language, context=None):
        prompt = self.build_prompt(text, language, context)
        
        response = self.client.invoke_model(
            modelId=self.model_id,
            body=json.dumps({
                "anthropic_version": "bedrock-2023-05-31",
                "max_tokens": 1000,
                "messages": [{"role": "user", "content": prompt}]
            })
        )
        
        return self.parse_response(response)
    
    def build_prompt(self, query, language, context):
        return f"""
        You are JanMitra AI, helping Indian communities access information.
        Language: {language}
        Query: {query}
        Context: {context or "None"}
        
        Provide helpful information about:
        - Market prices for agricultural products
        - Government schemes and eligibility
        - Financial assistance programs
        - Medical expense support
        - Current news and general knowledge
        
        Respond in {language} language only.
        """
```

## Technology Stack Details

### Core Technologies
- **Backend Framework**: FastAPI (Python) for high-performance async API handling
- **Serverless Computing**: AWS Lambda with Mangum adapter for FastAPI deployment
- **AI/ML**: Amazon Bedrock with Claude/Llama models for natural language processing
- **Speech-to-Text**: speech_recognition library with Google Speech Recognition API
- **Text-to-Speech**: gTTS (Google Text-to-Speech) for multi-language support
- **AWS Integration**: boto3 SDK for seamless AWS service integration
- **Telephony**: Twilio Voice API for call handling and audio streaming
- **Storage**: AWS S3 for audio files and cached responses

### Development Libraries
- **Audio Processing**: pydub for audio format conversion, librosa for audio analysis
- **HTTP Client**: httpx for async external API calls
- **Data Validation**: pydantic for request/response models
- **Logging**: structlog for structured logging
- **Configuration**: python-decouple for environment variable management

### Deployment and Infrastructure
- **Containerization**: Docker for local development and testing
- **Serverless Framework**: AWS SAM or Serverless Framework for deployment
- **CI/CD**: GitHub Actions for automated testing and deployment
- **Monitoring**: AWS CloudWatch for logging and metrics
- **Security**: AWS IAM for access control, environment variables for secrets

## Performance Requirements

### Latency Requirements
- Call connection: < 3 seconds via Twilio
- Speech recognition: < 3 seconds using speech_recognition library
- AI response generation: < 5 seconds via Amazon Bedrock
- Text-to-speech conversion: < 2 seconds using gTTS
- End-to-end response: < 10 seconds total

### Throughput Requirements
- Concurrent calls: Support 50+ simultaneous sessions (Lambda concurrency)
- Daily call volume: Handle 5,000+ calls per day
- Speech processing: 25+ concurrent speech recognition requests
- Bedrock API calls: 100+ requests per minute

### Reliability Requirements
- System uptime: 99% availability (AWS Lambda SLA)
- Call completion rate: 90% of initiated calls
- Speech recognition accuracy: 85%+ for supported languages
- Response accuracy: 80%+ for domain-specific queries

## Security and Privacy

### Data Protection
- Encrypt all audio data in transit using HTTPS/TLS
- Implement data retention policies (7 days for call recordings)
- Use AWS S3 server-side encryption for stored audio files
- Comply with Indian data protection regulations

### Access Control
- Use AWS IAM roles for Lambda function permissions
- Implement API key authentication for external API access
- Secure Twilio webhooks with signature validation
- Monitor and log all system access via CloudWatch

### Privacy Considerations
- Minimal data collection (only necessary for service functionality)
- No permanent storage of personal conversations
- Option for users to request data deletion
- No sharing of personal data with third parties

## Deployment Architecture

### AWS Lambda Deployment
- Single Lambda function handling all voice processing
- Environment variables for configuration (API keys, model IDs)
- VPC configuration if needed for external API access
- Reserved concurrency for predictable performance

### Twilio Integration
- Webhook URL pointing to Lambda function URL
- TwiML responses for call flow control
- Audio streaming for real-time processing
- Call recording configuration (optional)

### External API Integration
- Rate limiting and retry logic for external APIs
- Caching layer using Lambda memory for session data
- Fallback responses when external APIs are unavailable
- API key rotation and management

## Monitoring and Analytics

### System Monitoring
- AWS CloudWatch metrics for Lambda performance
- Custom metrics for speech recognition accuracy
- Response time monitoring across all components
- Error rate tracking and alerting

### Business Analytics
- Call volume and duration tracking
- Language usage statistics
- Query topic classification and trends
- User satisfaction indicators (call completion rates)

### Cost Optimization
- Lambda memory and timeout optimization
- S3 lifecycle policies for audio file cleanup
- Bedrock token usage monitoring
- External API usage tracking and optimization