# Memori Labs — Scraped Documentation

**Source:** https://memorilabs.ai
**Pages scraped:** 15
**Total characters:** 47177

---

## Python SDK Quickstart | Memori – Agent-native memory infrastructure

**URL:** https://memorilabs.ai/docs/memori-cloud/getting-started/python-quickstart

Python SDK Quickstart | Memori – Agent-native memory infrastructure
Copy
Python SDK Quickstart
Get started with Memori in under 3 minutes using Python. No database setup required — just your Memori API key and your favorite LLM provider.
In this example, we'll use Memori with OpenAI. Check out our
Integration
guides
for other LLM providers and
frameworks.
Prerequisites
Python 3.10 or higher
An OpenAI API key
A Memori API key from
app.memorilabs.ai
Step 1: Install Libraries
Install Memori and the OpenAI SDK:
Install Memori
pip
poetry
uv
pip
install
memori openai
Copy
Step 2: Set Environment Variables
Set your API keys as environment variables:
export
MEMORI_API_KEY
=
"your-memori-api-key"
export
OPENAI_API_KEY
=
"your-openai-api-key"
Copy
Step 3: Run Your First Memori Application
Create a new Python file
quickstart.py
and add the following code:
Setup & Configuration
Import libraries and initialize Memori with your API key and OpenAI client.
Memori reads your
MEMORI_API_KEY
from the environment automatically
llm.register()
wraps your LLM client for automatic memory capture
attribution()
links memories to a specific user and process
import
os
from
memori
import
Memori
from
openai
import
OpenAI
client
=
OpenAI
(
api_key
=
os
.
getenv
(
"OPENAI_API_KEY"
)
)
mem
=
Memori
(
)
.
llm
.
register
(
client
)
mem
.
attribution
(
entity_id
=
"user_123"
,
process_id
=
"test-ai-agent"
)
Copy
First Conversation
Tell the LLM a fact about yourself. Memori automatically captures the
conversation and processes it through Advanced Augmentation.
response
=
client
.
chat
.
completions
.
create
(
model
=
"gpt-4o-mini"
,
messages
=
[
{
"role"
:
"user"
,
"content"
:
"My favorite color is blue."
}
]
)
print
(
response
.
choices
[
0
]
.
message
.
content
+
"\n"
)
Copy
Memory Recall
Create a completely new client and Memori instance — no prior context
carried over. Memori automatically injects relevant facts via semantic
search, so the second response should correctly recall your favorite
color. This verifies recall from stored memories, not prior in-memory message history.
client
=
OpenAI
(
api_key
=
os
.
getenv
(
"OPENAI_API_KEY"
)
)
mem
=
Memori
(
)
.
llm
.
register
(
client
)
mem
.
attribution
(
entity_id
=
"user_123"
,
process_id
=
"test-ai-agent"
)
response
=
client
.
chat
.
completions
.
create
(
model
=
"gpt-4o-mini"
,
messages
=
[
{
"role"
:
"user"
,
"content"
:
"What's my favorite color?"
}
]
)
print
(
response
.
choices
[
0
]
.
message
.
content
+
"\n"
)
Copy
Step 4: Run the Application
Execute your Python file:
python quickstart.py
Copy
You should see the AI respond to both questions, with the second response correctly recalling that your favorite color is blue!
Step 5: Check the Dashboard
Visit
app.memorilabs.ai
to see your memory usage and try the Graph Explorer to interact with your memories visually.

---

## TypeScript SDK Quickstart | Memori – Agent-native memory infrastructure

**URL:** https://memorilabs.ai/docs/memori-cloud/getting-started/typescript-quickstart

TypeScript SDK Quickstart | Memori – Agent-native memory infrastructure
Copy
Typescript SDK Quickstart
Get started with Memori in under 3 minutes using TypeScript. No database setup required — just your Memori API key and your favorite LLM provider.
In this example, we'll use Memori with OpenAI. Check out our
Integration
guides
for other LLM providers.
Prerequisites
Node.js 18 or higher
An OpenAI API key
A Memori API key from
app.memorilabs.ai
Step 1: Install Libraries
Install Memori and the OpenAI SDK:
Install Memori
npm
yarn
pnpm
npm
install
@memorilabs/memori openai
Copy
Step 2: Set Environment Variables
Set your API keys as environment variables:
export
MEMORI_API_KEY
=
"your-memori-api-key"
export
OPENAI_API_KEY
=
"your-openai-api-key"
Copy
Step 3: Run Your First Memori Application
Create a new file
quickstart.ts
and add the following code:
Setup & Configuration
Import libraries and initialize Memori with your API key and OpenAI client.
Memori reads your
MEMORI_API_KEY
from the environment automatically
llm.register()
wraps your LLM client for automatic memory capture
attribution()
links memories to a specific user and process
import
OpenAI
from
'openai'
;
import
{
Memori
}
from
'@memorilabs/memori'
;
const
client
=
new
OpenAI
(
)
;
const
mem
=
new
Memori
(
)
.
llm
.
register
(
client
)
;
mem
.
attribution
(
'user_123'
,
'test-ai-agent'
)
;
Copy
First Conversation
Tell the LLM a fact about yourself. Memori automatically captures the
conversation and processes it through Advanced Augmentation.
const
response
=
await
client
.
chat
.
completions
.
create
(
{
model
:
'gpt-4o-mini'
,
messages
:
[
{
role
:
'user'
,
content
:
'My favorite color is blue.'
}
]
,
}
)
;
console
.
log
(
response
.
choices
[
0
]
.
message
.
content
+
'\n'
)
;
Copy
Memory Recall
Create a completely new client and Memori instance — no prior context
carried over. Memori automatically injects relevant facts via semantic
search, so the second response should correctly recall your favorite
color. This verifies recall from stored memories, not prior in-memory message history.
const
client2
=
new
OpenAI
(
)
;
const
mem2
=
new
Memori
(
)
.
llm
.
register
(
client2
)
;
mem2
.
attribution
(
'user_123'
,
'test-ai-agent'
)
;
const
response2
=
await
client2
.
chat
.
completions
.
create
(
{
model
:
'gpt-4o-mini'
,
messages
:
[
{
role
:
'user'
,
content
:
"What's my favorite color?"
}
]
,
}
)
;
console
.
log
(
response2
.
choices
[
0
]
.
message
.
content
+
'\n'
)
;
Copy
Step 4: Run the Application
Execute your TypeScript file:
npx tsx quickstart.ts
Copy
You should see the AI respond to both questions, with the second response correctly recalling that your favorite color is blue!
Step 5: Check the Dashboard
Visit
app.memorilabs.ai
to see your memory usage and try the Graph Explorer to interact with your memories visually.

---

## Installation | Memori – Agent-native memory infrastructure

**URL:** https://memorilabs.ai/docs/memori-cloud/getting-started/installation

Installation | Memori – Agent-native memory infrastructure
Copy
Installation
Get Memori installed and connected to Memori Cloud in a few steps.
Python
Install Memori
Install Memori (Python)
pip
poetry
uv
pip
install
memori
Copy
Install Your LLM Provider
Install the SDK for your preferred LLM provider:
LLM Provider SDKs (Python)
OpenAI
Anthropic
Google Gemini
xAI Grok
Nebius AI Studio
AWS Bedrock
LangChain
Pydantic AI
pip
install
openai
Copy
TypeScript
The TypeScript SDK is for Memori Cloud only. For self-hosted setups, use the
Python SDK
.
Install Memori
Install Memori (TypeScript)
npm
yarn
pnpm
npm
install
@memorilabs/memori
Copy
Install Your LLM Provider
LLM Provider SDKs (TypeScript)
OpenAI
Anthropic
Google Gemini
npm
install
openai
Copy
Set Your API Key
Sign up at
app.memorilabs.ai
to get your Memori API key. The SDK reads it automatically from the environment:
Name
MEMORI_API_KEY
Type
string
Required
Required
Description
Your Memori API key from
app.memorilabs.ai
connects your application to Memori Cloud.
Set this as an environment variable. The Memori SDK reads it automatically on initialization.
API Key Setup
Environment Variable
.env File
export
MEMORI_API_KEY
=
"your-memori-api-key"
Copy
Set Your LLM Provider Key
You'll also need an API key for your LLM provider:
# OpenAI
export
OPENAI_API_KEY
=
"your-openai-key"
# Anthropic
export
ANTHROPIC_API_KEY
=
"your-anthropic-key"
# Google Gemini
export
GOOGLE_API_KEY
=
"your-google-key"
Copy
Verify Installation
Verify Installation
Python
TypeScript
pip show memori
Copy

---

## Use Cases | Memori – Agent-native memory infrastructure

**URL:** https://memorilabs.ai/docs/memori-cloud/getting-started/use-cases

Use Cases | Memori – Agent-native memory infrastructure
Copy
Use Cases
Memori is designed for any application where AI agents need to remember context across conversations. Here are the most common use cases.
Customer Support Chatbots
Build support bots that remember customer history, preferences, and past issues. No more "Can you repeat your account number?" — Memori recalls context automatically.
Benefits:
Remember customer preferences and history
Recall previous support tickets and resolutions
Personalize responses based on past interactions
Track issues across multiple sessions
Customer Support
Python
TypeScript
from
memori
import
Memori
from
openai
import
OpenAI
client
=
OpenAI
(
)
mem
=
Memori
(
)
.
llm
.
register
(
client
)
# Each customer gets their own memory space
mem
.
attribution
(
entity_id
=
"customer_456"
,
process_id
=
"support_bot"
)
# Memori automatically recalls relevant context
response
=
client
.
chat
.
completions
.
create
(
model
=
"gpt-4o-mini"
,
messages
=
[
{
"role"
:
"user"
,
"content"
:
"I'm having that issue again"
}
]
)
# Memori injects: "Customer previously reported
# login timeout issues on 2024-01-15"
Copy
Personalized AI Assistants
Create AI assistants that learn and adapt to each user over time. Memori builds a profile of preferences, skills, and context that makes every interaction more relevant.
Benefits:
Learn coding preferences and tech stack
Remember project context across sessions
Adapt communication style to user preferences
Build long-term user profiles automatically
Personalized AI
Python
TypeScript
from
memori
import
Memori
from
anthropic
import
Anthropic
client
=
Anthropic
(
)
mem
=
Memori
(
)
.
llm
.
register
(
client
)
mem
.
attribution
(
entity_id
=
"developer_789"
,
process_id
=
"code_assistant"
)
# Over time, Memori learns:
# - "Uses Python 3.12 with FastAPI"
# - "Prefers type hints and dataclasses"
# - "Works on e-commerce platform"
response
=
client
.
messages
.
create
(
model
=
"claude-sonnet-4-5-20250929"
,
max_tokens
=
1024
,
messages
=
[
{
"role"
:
"user"
,
"content"
:
"How should I structure this endpoint?"
}
]
)
Copy
Multi-Agent Workflows
Coordinate multiple AI agents that share context through Memori. Each agent contributes to a shared memory space while maintaining its own process identity and conversation history.
Benefits:
Share context between specialized agents
Track which agent contributed what information
Maintain conversation continuity across handoffs
Build collective knowledge graphs
Multi-Agent
Python
TypeScript
from
memori
import
Memori
from
openai
import
OpenAI
client
=
OpenAI
(
)
mem
=
Memori
(
)
.
llm
.
register
(
client
)
# Research agent gathers information
mem
.
attribution
(
entity_id
=
"project_alpha"
,
process_id
=
"research_agent"
)
client
.
chat
.
completions
.
create
(
model
=
"gpt-4o-mini"
,
messages
=
[
{
"role"
:
"user"
,
"content"
:
"Research competitor pricing"
}
]
)
# Analysis agent recalls research findings
mem
.
attribution
(
entity_id
=
"project_alpha"
,
process_id
=
"analysis_agent"
)
# Memori shares context across agents
# for the same entity
Copy
For runnable versions of these examples and more, see the
examples
folder
on GitHub.

---

## Architecture | Memori – Agent-native memory infrastructure

**URL:** https://memorilabs.ai/docs/memori-cloud/concepts/architecture

Architecture | Memori – Agent-native memory infrastructure
Copy
Architecture
Memori Cloud is a managed memory platform for AI applications. Connect your LLM client, set attribution, and Memori handles the rest — storage, augmentation, knowledge graph construction, and recall.
System Overview
Core Components
Your Application
Your code and existing LLM client. It sends requests through the Memori SDK and receives model responses as usual.
Memori SDK
The integration layer between your app and Memori Cloud. It provides LLM wrappers, attribution, and the Recall API.
Memori Cloud
The managed backend that processes captured conversations and powers storage, augmentation, and recall services.
Managed Storage
Stores conversations, sessions, and facts for each attribution scope.
Advanced Augmentation
Processes raw conversation data into structured memory through fact extraction, embeddings, and knowledge graph construction.
Recall Engine
Surfaces the right memories at the right time — semantic search over stored memory, intelligent ranking and decay, and seamless injection of relevant context into every LLM call so your AI stays contextually aware.
Configuration
Setting up Memori requires only your API key and attribution:
Configuration
Python
TypeScript
from
memori
import
Memori
from
openai
import
OpenAI
# Set MEMORI_API_KEY as an environment variable
# export MEMORI_API_KEY="your-memori-api-key"
client
=
OpenAI
(
)
mem
=
Memori
(
)
.
llm
.
register
(
client
)
mem
.
attribution
(
entity_id
=
"user_123"
,
process_id
=
"my_agent"
)
Copy
Data Flow
Conversation Capture
— Every LLM call through the wrapped client is captured and sent to Memori Cloud. Your app gets the response immediately.
Attribution Tracking
— Attribution links every conversation to a specific entity and process so memories are properly scoped and indexed.
Augmentation
— After a conversation completes, Memori Cloud processes it asynchronously — extracts facts, generates embeddings, and builds knowledge graph triples.
Recall
— On the next LLM call, Memori embeds the query, performs vector search across the entity's stored facts, and injects the most relevant memories into the context.

---

## How Memori Works | Memori – Agent-native memory infrastructure

**URL:** https://memorilabs.ai/docs/memori-cloud/concepts/how-memory-works

How Memori Works | Memori – Agent-native memory infrastructure
Copy
How Memori Works
Memori gives your AI application long-term memory. Instead of forgetting everything after each conversation, your AI can remember facts, preferences, and context across sessions and across different applications.
Attribution
Every memory in Memori is tagged with three dimensions:
who
(entity),
what
(process), and
which conversation
(session).
Entity (
entity_id
)
— The person, place, or thing generating memories. Typically a user ID (e.g.,
"user_alice"
,
"company_acme"
).
Process (
process_id
)
— The agent, program, or workflow creating memories (e.g.,
"support_bot"
,
"code_review_agent"
).
Session (
session_id
)
— Groups related LLM interactions into a conversation thread. Auto-generated as a UUID by default.
The combination of
entity_id
+
process_id
+
session_id
creates a unique memory scope — different users have isolated memories, the same user can have different context in different applications, and each conversation is tracked separately.
Attribution
Python
TypeScript
from
memori
import
Memori
from
openai
import
OpenAI
client
=
OpenAI
(
)
mem
=
Memori
(
)
.
llm
.
register
(
client
)
# Set attribution before any LLM calls
mem
.
attribution
(
entity_id
=
"user_alice"
,
process_id
=
"support_bot"
)
# session_id is auto-generated
response
=
client
.
chat
.
completions
.
create
(
model
=
"gpt-4o-mini"
,
messages
=
[
{
"role"
:
"user"
,
"content"
:
"I prefer dark mode."
}
]
)
Copy
Memory Types
When you have a conversation through a Memori-wrapped LLM client, Advanced Augmentation extracts structured memories in the background:
Type
What it captures
Example
Facts
Objective information with embeddings
"User uses PostgreSQL for production databases"
Preferences
Choices, opinions, and tastes
"Prefers concise answers"
Skills & Knowledge
Abilities and expertise levels
"Experienced with React (5 years)"
Attributes
Process-level information about the agent
"Handles billing and subscription queries"
How Recall Works
Recall brings stored memories back into your AI conversations. There are two modes.
Automatic Recall (Default)
On every LLM call, Memori automatically:
Intercepts the outbound request
Uses semantic search to find relevant facts for the current entity
Injects the most relevant memories into the system prompt
Forwards the enriched request to the LLM
No extra code required — it happens transparently.
Manual Recall
Use mem.recall() to retrieve memories explicitly — useful for building custom prompts, displaying memories in a UI, or debugging.
Manual Recall
Python
TypeScript
from
memori
import
Memori
mem
=
Memori
(
)
mem
.
attribution
(
entity_id
=
"user_alice"
,
process_id
=
"support_bot"
)
facts
=
mem
.
recall
(
"coding preferences"
,
limit
=
5
)
for
fact
in
facts
:
print
(
f"Fact:
{
fact
.
content
}
"
)
print
(
f"Score:
{
fact
.
similarity
:
.4f
}
"
)
Copy
Each returned fact includes
id
,
content
,
similarity
(0–1 relevance score),
rank_score
, and
date_created
.
Recall Configuration
Memori uses semantic search (vector similarity) to find relevant facts. You can tune recall behavior with:
Option
Default
Description
mem.config.recall_relevance_threshold
0.1
Minimum similarity score for a fact to be included
mem.config.recall_embeddings_limit
1000
Maximum number of embeddings to compare against
Recall Configuration
Python
TypeScript
# Example: tune recall for broader or narrower results
mem
.
config
.
recall_relevance_threshold
=
0.05
# Lower = more results
mem
.
config
.
recall_embeddings_limit
=
500
# Reduce for lower memory usage
Copy
Memory Lifecycle
Conversation
— Your user talks to your AI through the wrapped LLM client
Capture
— Memori intercepts and stores the raw conversation
Augmentation
— Advanced Augmentation processes the conversation asynchronously, extracting structured memories
Extraction
— Facts, preferences, skills, and attributes are identified
Storage
— Extracted memories are stored in Memori Cloud with vector embeddings
Recall
— On the next LLM call, relevant memories are retrieved and injected into context

---

## Advanced Augmentation | Memori – Agent-native memory infrastructure

**URL:** https://memorilabs.ai/docs/memori-cloud/concepts/advanced-augmentation

Advanced Augmentation | Memori – Agent-native memory infrastructure
Copy
Advanced Augmentation
Advanced Augmentation is the AI engine inside Memori Cloud that turns raw conversations into structured, searchable memories. It runs asynchronously in the background to minimize impact on your response path.
What It Does
When your application has a conversation through a Memori-wrapped LLM client, the augmentation engine:
Reads the full conversation (user messages and AI responses)
Identifies facts, preferences, skills, and attributes
Extracts semantic triples (subject-predicate-object relationships)
Generates vector embeddings for semantic search
Stores everything in your managed memory space
No extra code required — just initialize Memori and set attribution.
How It Works
The augmentation flow is fully asynchronous and designed to avoid blocking your main request path.
Your app makes an LLM call through the wrapped client
Memori returns the response immediately
In the background, the conversation is queued for processing
The augmentation engine extracts structured memories
Memories are stored in Memori Cloud for future recall
Advanced Augmentation
Code
TypeScript
from
memori
import
Memori
from
openai
import
OpenAI
client
=
OpenAI
(
)
mem
=
Memori
(
)
.
llm
.
register
(
client
)
mem
.
attribution
(
entity_id
=
"user_123"
,
process_id
=
"my_agent"
)
# This returns immediately — no augmentation delay
response
=
client
.
chat
.
completions
.
create
(
model
=
"gpt-4o-mini"
,
messages
=
[
{
"role"
:
"user"
,
"content"
:
"I love hiking in the mountains."
}
]
)
print
(
response
.
choices
[
0
]
.
message
.
content
)
Extraction Types
Type
What it captures
Scope
Facts
Objective information with vector embeddings
Per entity — shared across processes
Preferences
User choices, opinions, and tastes
Per entity
Skills & Knowledge
Abilities and expertise levels
Per entity
Attributes
Process-level information about what your agent handles
Per process
Semantic Triples
Advanced Augmentation uses named-entity recognition to extract semantic triples (subject, predicate, object). These form the building blocks of the
Knowledge Graph
.
Example
— from
"My favorite database is PostgreSQL and I use it with FastAPI"
:
Subject
Predicate
Object
user
favorite_database
PostgreSQL
user
uses
FastAPI
user
uses_with
PostgreSQL + FastAPI
Memori automatically deduplicates triples — if the same fact is mentioned multiple times, it increments the mention count and updates the timestamp.
Context Recall
When a query is sent to an LLM through a wrapped client, Memori automatically:
Intercepts the outbound LLM call
Uses semantic search to find entity facts matching the query
Ranks facts by vector similarity
Injects the most relevant facts into the system prompt
Forwards the enriched request to the LLM provider

---

## Async Patterns | Memori – Agent-native memory infrastructure

**URL:** https://memorilabs.ai/docs/memori-cloud/concepts/async-patterns

Async Patterns | Memori – Agent-native memory infrastructure
Copy
Async Patterns
Memori works with async/await out of the box in both Python and TypeScript. In Python, use
AsyncOpenAI
or
AsyncAnthropic
instead of their sync counterparts — everything else stays the same. TypeScript is natively async.
When to Use Async
Scenario
Python
TypeScript
Why
Web servers
Yes
Default
Concurrent request handling
Chatbots with many users
Yes
Default
Non-blocking I/O
CLI scripts
No
Default
Sync is simpler in Python
Jupyter notebooks
No
—
Event loop already running
TypeScript is natively async — all Memori SDK calls return Promises. No special async client or
asyncio
setup is needed.
Basic Async Setup
Async Setup
Python
TypeScript
import
asyncio
from
memori
import
Memori
from
openai
import
AsyncOpenAI
client
=
AsyncOpenAI
(
)
mem
=
Memori
(
)
.
llm
.
register
(
client
)
mem
.
attribution
(
entity_id
=
"user_123"
,
process_id
=
"async_agent"
)
async
def
main
(
)
:
response
=
await
client
.
chat
.
completions
.
create
(
model
=
"gpt-4o-mini"
,
messages
=
[
{
"role"
:
"user"
,
"content"
:
"I prefer async Python."
}
]
)
print
(
response
.
choices
[
0
]
.
message
.
content
)
asyncio
.
run
(
main
(
)
)
Copy
Web Server Example
Web Server
Python
TypeScript
import
os
from
fastapi
import
FastAPI
from
pydantic
import
BaseModel
from
memori
import
Memori
from
openai
import
AsyncOpenAI
app
=
FastAPI
(
)
class
ChatRequest
(
BaseModel
)
:
message
:
str
@app
.
post
(
"/chat/{user_id}"
)
async
def
chat
(
user_id
:
str
,
req
:
ChatRequest
)
:
client
=
AsyncOpenAI
(
api_key
=
os
.
getenv
(
"OPENAI_API_KEY"
)
)
mem
=
Memori
(
)
.
llm
.
register
(
client
)
mem
.
attribution
(
entity_id
=
user_id
,
process_id
=
"fastapi_async"
)
response
=
await
client
.
chat
.
completions
.
create
(
model
=
"gpt-4o-mini"
,
messages
=
[
{
"role"
:
"user"
,
"content"
:
req
.
message
}
]
)
return
{
"response"
:
response
.
choices
[
0
]
.
message
.
content
}
Copy

---

## Multi-User Support | Memori – Agent-native memory infrastructure

**URL:** https://memorilabs.ai/docs/memori-cloud/concepts/multi-user-support

Multi-User Support | Memori – Agent-native memory infrastructure
Copy
Multi-User Support
Memori provides built-in multi-user and multi-process isolation through its attribution system. Each combination of entity, process, and session creates an isolated memory space — user A never sees user B's memories, and your support bot has different context than your sales bot.
Isolation Model
What's Shared vs Isolated
Data
Scope
Facts
Per entity — shared across all processes
Preferences
Per entity
Skills
Per entity
Attributes
Per process
Conversations
Per entity + process + session
Sessions
Per entity + process (auto-generated UUID)
Knowledge Graph
Per entity
Examples
Per-User Isolation
Python
TypeScript
from
memori
import
Memori
from
openai
import
OpenAI
client
=
OpenAI
(
)
mem
=
Memori
(
)
.
llm
.
register
(
client
)
# User A's conversations
mem
.
attribution
(
entity_id
=
"user_alice"
,
process_id
=
"support_bot"
)
response
=
client
.
chat
.
completions
.
create
(
model
=
"gpt-4o-mini"
,
messages
=
[
{
"role"
:
"user"
,
"content"
:
"I prefer dark mode"
}
]
)
# User B's conversations — completely isolated
mem
.
attribution
(
entity_id
=
"user_bob"
,
process_id
=
"support_bot"
)
response
=
client
.
chat
.
completions
.
create
(
model
=
"gpt-4o-mini"
,
messages
=
[
{
"role"
:
"user"
,
"content"
:
"What are my preferences?"
}
]
)
# Bob will NOT see Alice's preferences
Copy
Multi-Process
Python
TypeScript
from
memori
import
Memori
from
openai
import
OpenAI
client
=
OpenAI
(
)
mem
=
Memori
(
)
.
llm
.
register
(
client
)
# Same user, different processes
mem
.
attribution
(
entity_id
=
"user_alice"
,
process_id
=
"support_bot"
)
response
=
client
.
chat
.
completions
.
create
(
model
=
"gpt-4o-mini"
,
messages
=
[
{
"role"
:
"user"
,
"content"
:
"I use PostgreSQL for my databases"
}
]
)
# Switch to a different process for the same user
mem
.
attribution
(
entity_id
=
"user_alice"
,
process_id
=
"sales_bot"
)
# The sales bot can recall Alice's facts (like "uses PostgreSQL")
# because facts are shared across processes for the same entity.
response
=
client
.
chat
.
completions
.
create
(
model
=
"gpt-4o-mini"
,
messages
=
[
{
"role"
:
"user"
,
"content"
:
"What databases do I use?"
}
]
)
Copy
Session Management
Python
TypeScript
from
memori
import
Memori
from
openai
import
OpenAI
client
=
OpenAI
(
)
mem
=
Memori
(
)
.
llm
.
register
(
client
)
mem
.
attribution
(
entity_id
=
"user_alice"
,
process_id
=
"support_bot"
)
# Get the current session ID
current_session
=
mem
.
config
.
session_id
# Start a new conversation group
mem
.
new_session
(
)
# Or restore a previous session
mem
.
set_session
(
current_session
)
Copy
Common Patterns
Web Application
Set the entity ID from the authenticated user. Works with Flask, FastAPI, Django, or any web framework.
Common Patterns
Python
TypeScript
from
memori
import
Memori
from
openai
import
OpenAI
def
handle_chat
(
user_id
:
str
,
message
:
str
)
:
client
=
OpenAI
(
)
mem
=
Memori
(
)
.
llm
.
register
(
client
)
mem
.
attribution
(
entity_id
=
user_id
,
process_id
=
"web_assistant"
)
response
=
client
.
chat
.
completions
.
create
(
model
=
"gpt-4o-mini"
,
messages
=
[
{
"role"
:
"user"
,
"content"
:
message
}
]
)
return
response
.
choices
[
0
]
.
message
.
content
Copy
Multi-Agent System
Give each agent a unique process ID. Facts are shared across agents for the same entity, but each agent maintains its own conversation history.
Multi-Agent System
Python
TypeScript
from
memori
import
Memori
from
openai
import
OpenAI
def
create_agent
(
user_id
:
str
,
agent_name
:
str
)
:
client
=
OpenAI
(
)
mem
=
Memori
(
)
.
llm
.
register
(
client
)
mem
.
attribution
(
entity_id
=
user_id
,
process_id
=
agent_name
)
return
client
# Three agents, one user, shared facts
support
=
create_agent
(
"user_alice"
,
"support_agent"
)
sales
=
create_agent
(
"user_alice"
,
"sales_agent"
)
onboard
=
create_agent
(
"user_alice"
,
"onboarding_agent"
)
Copy

---

## Knowledge Graph | Memori – Agent-native memory infrastructure

**URL:** https://memorilabs.ai/docs/memori-cloud/concepts/knowledge-graph

Knowledge Graph | Memori – Agent-native memory infrastructure
Copy
Knowledge Graph
Memori automatically builds a knowledge graph from your AI conversations. Each time Advanced Augmentation processes a conversation, it extracts structured relationships — semantic triples — and connects them into a graph. This powers richer recall and gives your AI deeper understanding of each user.
How It Works
Conversation captured
— Your user talks to your AI through the Memori-wrapped LLM client
Augmentation processes
— Memori Cloud analyzes the conversation in the background
NER extraction
— Named-entity recognition identifies key entities and relationships
Triple creation
— Relationships are expressed as subject-predicate-object triples
Graph storage
— Triples are stored and deduplicated in the knowledge graph
Recall ready
— The graph is available for semantic search on subsequent LLM calls
Semantic Triples
Every fact in the knowledge graph is a semantic triple — a three-part statement:
[Subject]
[Predicate]
[Object]
.
"Alice" "prefers" "dark mode"
"PostgreSQL" "is" "a relational database"
"The project" "uses" "FastAPI"
Example Extraction
From
"My favorite database is PostgreSQL and I use it with FastAPI for our REST APIs. I've been using Python for about 8 years"
:
Subject
Predicate
Object
user
favorite_database
PostgreSQL
user
uses
FastAPI
user
uses_for
REST APIs
user
uses_with
PostgreSQL + FastAPI
user
experience_years
Python (8 years)
Over time, as more conversations happen, the graph grows richer. Memori connects new facts to existing ones, building a comprehensive picture of each entity.
Visualizing the Graph
The Memori Playground at
app.memorilabs.ai
includes a
Memory Graph Viewer
that shows:
Element
What it shows
Nodes
Subjects and objects from semantic triples
Edges
Predicates (relationships) between nodes
Mention counts
How often a fact was discussed across sessions
Timestamps
When facts were first and last seen
Scope
The knowledge graph follows the same scoping rules as other memory types:
Aspect
Scope
Triples
Per entity — shared across all processes
Visibility
All processes for an entity can see and use the graph
Growth
Conversations from any process contribute to the entity's graph
If Alice tells your support bot about PostgreSQL, your code assistant also knows she uses PostgreSQL.
Querying the Graph
The knowledge graph is automatically used during recall. When you call
mem.recall()
or make an LLM call through a wrapped client, Memori searches across both extracted facts and the knowledge graph to find the most relevant context.

---

## Overview | Memori – Agent-native memory infrastructure

**URL:** https://memorilabs.ai/docs/memori-cloud/benchmark/overview

Overview | Memori – Agent-native memory infrastructure
Copy
LoCoMo Benchmark Overview
As large language models (LLMs) evolve into autonomous agents, persistent memory at the API layer is essential for enabling context-aware behavior across LLMs and multi-session interactions. Existing approaches force vendor lock-in and rely on injecting large volumes of raw conversation into prompts, leading to high token costs and degraded performance.
We introduce Memori, a LLM-agnostic persistent memory layer that treats memory as a data structuring problem. Its Advanced Augmentation pipeline converts unstructured dialogue into compact semantic triples and conversation summaries, enabling precise retrieval and coherent reasoning.
Evaluated on the LoCoMo benchmark, Memori achieves 81.95% accuracy, outperforming existing memory systems while using only 1,294 tokens per query (~5% of full context). This results in substantial cost reductions, including 67% fewer tokens than competing approaches and over 20× savings compared to full-context methods.
These results show that effective memory in LLM agents depends on structured representations instead of larger context windows, enabling scalable and cost-efficient deployment.
Introduction
In recent years, large language models (LLMs) have rapidly evolved into fully sophisticated AI agents. These foundation-model-powered systems have demonstrated strong performance across diverse domains, including research, software engineering, and scientific discovery, pushing the trajectory toward more general and adaptive intelligence. As the field matures, it is evident that modern agents extend beyond a pure LLM backbone and incorporate additional capabilities such as reasoning, planning, perception, memory, and tool use. Together, these components transform LLMs from static conditional generators into adaptive systems capable of interacting with external environments and improving over time.
Large language models (LLMs) have quickly become sophisticated AI agents. These foundation-model-powered systems perform well in research, software engineering, and scientific discovery, driving the move toward general intelligence. Modern agents now go beyond using only LLMs by adding reasoning, planning, perception, memory, and tool use. These components let LLMs act as adaptive systems that interact with their environments and improve over time.
Among these capabilities, memory stands out as a foundational pillar. Unlike reasoning or tool use, which are increasingly internalized within model parameters, memory remains largely dependent on external system design. This dependency arises because LLM parameters cannot be updated in real time during deployment. Memory mechanisms, therefore, play a key role in enabling agents to persist information across interactions, adapt to user context, and evolve based on experience.
This reliance on external memory is especially apparent from an application perspective: persistent memory is essential. Domains such as personalized assistants, recommendation systems, social simulations, and complex investigative workflows all require agents to retain and reason over historical information. Without memory, these systems behave as stateless responders, repeatedly reprocessing context and failing to build continuity over time. From a broader research perspective, agents’ ability to continually evolve through interaction is central to the pursuit of general intelligence. This capacity is fundamentally grounded in memory
Enabling long-term, cross-session, cross-model memory introduces significant challenges. Naively storing and injecting past interactions into the prompt leads to rapidly growing context windows. This increases both cost and instability. As context size grows, models become more prone to overlooking critical information. They may produce inconsistent outputs and suffer from what is commonly referred to as
context rot
, in which relevant information is present but not effectively used.
These limitations highlight a key insight: memory in LLM systems is not simply a storage problem, but a structuring problem. The challenge is to transform noisy, unstructured conversational data into representations that are efficient to retrieve. These representations must also be effective for downstream reasoning.
Memori implements this as a persistent memory layer that incrementally distills conversational data into structured representations. This process is handled by Advanced Augmentation, a memory creation pipeline that extracts, compresses, and organizes high-signal information from raw interactions for efficient retrieval and downstream use. Through empirical evaluation on the LoCoMo benchmark, we demonstrate that high-quality memory structuring enables strong reasoning performance while dramatically reducing the number of tokens required in the prompt, thereby improving the cost-efficiency and scalability of LLM agents.
System Architecture
As depicted in Figure 1, Memori operates as a decoupled memory layer positioned between the application logic and the underlying LLM. The system integrates via a lightweight
Memori SDK
, seamlessly wrapping existing LLM clients to intercept requests and manage memory natively.
The core differentiators of the Memori architecture lie in how it structures unstructured data and how it intelligently retrieves that data for reasoning.
Advanced Augmentation: Structuring the Unstructured
Raw conversation logs are noisy, filled with colloquialisms, pleasantries, self-corrections, and tangential discussions. When these raw, unstructured transcripts are directly chunked and embedded, as is standard in traditional RAG architectures, the resulting vector space becomes heavily cluttered. Direct retrieval from this noisy data is highly inefficient, leading to false positives, contradictory context, and massively inflated token consumption during the generation phase.
To solve this,
Advanced Augmentation
functions as an automated cognitive filter. It is a background memory creation pipeline designed to distill raw dialogue into searchable memory assets, shifting the system's memory from mere text storage to an organized knowledge base.
Semantic Extraction & Triple Generation:
Rather than saving sentences, the pipeline deconstructs dialogue messages into atomic units of knowledge. It actively scans conversations for concrete facts, user preferences, constraints, and evolving attributes, structuring them into semantic triples (subject–predicate–object). Each triple is then linked to the exact conversation in which it was mentioned. This design delivers two key advantages. First, it produces a low-noise, high-signal index that improves vector search retrieval accuracy. Second, it functions as a compression layer.
Conversation Summarization:
While semantic triples excel at capturing granular, static facts, they inherently strip away the surrounding context. An isolated triple might state what a user prefers, but it lacks the narrative of
why
a decision was made or how a user’s goal evolved throughout a specific interaction. To bridge this gap, the pipeline simultaneously generates Conversation Summaries. These are concise, high-level overviews of specific conversational threads that capture the user’s overarching intent, the dialogue's chronological progression, and the task's implicit context. Because triples are tied to their source, each individual triple can be directly linked to the proper summary of the conversation in which it appears, allowing the system to easily retrieve the background story behind any isolated fact.
Advanced Augmentation creates an interconnected, dual-layered memory asset: Triples provide the precise, token-efficient facts needed for exact recall, while Conversation Summaries provide the cohesive narrative flow required for the LLM to understand temporal changes and execute complex reasoning. By linking atomic triples directly to the summaries of the conversations they originated from, the system ensures that granular facts are never divorced from their broader context.

---

## Overview | Memori – Agent-native memory infrastructure

**URL:** https://memorilabs.ai/docs/memori-cloud/mcp/overview

Overview | Memori – Agent-native memory infrastructure
Copy
Memori MCP (Model Context Protocol)
memori-mcp
is the official
Memori
MCP server. Connect it to your AI agent to give it long-term memory: recall relevant facts before answering, store durable preferences after responding, and maintain context across sessions.
Why Memori MCP?
Memori turns stateless agents into
stateful systems
by providing structured, persistent memory that works across sessions and workflows.
Persistent state beyond prompts
— Most agents rely on prompt context and lose state between runs. Memori provides
durable, structured memory
so agents can retain facts, decisions, and outcomes over time.
Memory from execution (not just natural language)
— Traditional systems extract memory from chat. Memori builds memory from
agent execution itself
— including tool calls, decisions, and results. This enables true
agent-native memory
, not just conversational recall.
Lower cost, higher accuracy
— Instead of expanding prompt context, Memori retrieves only what matters.
Significantly reduced token usage
Faster responses
Improved accuracy vs long-context approaches
Works with any MCP client and production-ready
- No SDK, no code changes, just config
Memori is
state infrastructure for production agents
— enabling persistent memory, efficient retrieval, and structured context across both natural language and agent execution.
Server Details
Property
Value
Server
Memori MCP
Endpoint
https://api.memorilabs.ai/mcp/
Transport
Stateless HTTP
Auth
API key via request headers
Headers
Name
X-Memori-API-Key
Type
string
Required
Required
Description
Your Memori API key from
app.memorilabs.ai
.
Name
X-Memori-Entity-Id
Type
string
Required
Required
Description
Stable end-user or entity identifier (e.g.
user_123
).
Name
X-Memori-Process-Id
Type
string
Description
Optional process, app, or workflow identifier (e.g.
my_agent
) for memory isolation.
session_id
is derived automatically as
<entity_id>-<UTC year-month-day:hour>
. You do not need to provide it.
Tools
recall
Fetches relevant memories at the start of a user turn.
Name
query
Type
string
Required
Required
Description
The latest user message — typically passed verbatim.
entity_id
is read from MCP headers.
process_id
is read when provided. Returns a structured memory payload with relevant context.
advanced_augmentation
Stores durable memory after the agent has drafted a response.
Name
user_message
Type
string
Required
Required
Description
The user's message for this turn.
Name
assistant_response
Type
string
Required
Required
Description
The assistant's response for this turn.
entity_id
is read from MCP headers.
process_id
is read when provided. Returns a confirmation:
memory being created
.
Example Agent Flow
Given the user message:
"I prefer Python and use uv for dependency management."
Agent calls
recall
with the user message as
query
Agent composes a response using any returned facts
Agent sends the response to the user
Agent calls
advanced_augmentation
with the
user_message
and
assistant_response
On a later turn like
"Write a hello world script"
, the agent recalls the Python + uv preference and personalizes its response.
Validation Checklist
After configuring your client, verify the setup:
MCP server shows as connected and healthy in your client UI
Tools list includes
recall
and
advanced_augmentation
Calls return non-401 responses
recall
returns memories for known entities
advanced_augmentation
returns
memory being created

---

## Overview | Memori – Agent-native memory infrastructure

**URL:** https://memorilabs.ai/docs/memori-cloud/openclaw/overview

Overview | Memori – Agent-native memory infrastructure
Copy
OpenClaw Overview
By default, OpenClaw agents forget everything between sessions. The Memori plugin fixes that. It watches conversations, extracts what matters, and brings it back when relevant — automatically.
The Problem with OpenClaw's Built-In Memory
OpenClaw ships with a basic memory layer, but it has fundamental limitations that break down at scale:
Limitation
What happens
Flat markdown files
Memory lives in plain text files with no structure or relationships. The agent reads and writes large chunks of text with no way to index, query, or deduplicate facts.
Context compaction
As sessions grow longer, important details begin to disappear. Memory gets lost when context is compressed to stay within token limits.
No relationship reasoning
OpenClaw retrieves semantically similar text, but cannot understand relationships between facts or connect them to each other.
Cross-project noise
When working across multiple projects, memories are not isolated. Searches return irrelevant results from other contexts, polluting the agent's responses.
No user isolation
Users do not have their own isolated memories. Memories bleed across users and data is mixed, creating privacy and relevance issues.
What Changes When You Add Memori?
The Memori plugin replaces OpenClaw's flat-file memory workflow with managed, structured memory that is scoped by
entity_id
,
process_id
, and
session_id
and enriched automatically through OpenClaw's existing hooks.
1. Structured memory storage
Instead of raw markdown blobs, Memori stores conversations, facts, preferences, and knowledge-graph triples as structured records tied to an entity, process, and session. Facts are extracted as subject-predicate-object relationships, deduplicated over time, and connected into a graph so related memories stay queryable instead of being buried in text files.
2. Advanced Augmentation
After each conversation, Memori processes the user and assistant exchange asynchronously in the background, identifies facts, preferences, skills, and attributes, generates embeddings for semantic search, and updates the knowledge graph without blocking the agent's response path.
3. Intelligent Recall
Before the agent responds, Memori searches the current entity's stored facts and knowledge graph, ranks memories by semantic relevance and importance, and injects the most useful context into the prompt so durable knowledge survives context-window compression.
4. Production-ready observability
Memori Cloud gives you dashboard visibility into memory creation, recalls, cache hit rate, sessions, quota usage, top subjects, per-memory retrieval metrics, and knowledge-graph relationships, so you can inspect what was stored and how recall is behaving in production.
The plugin still remains drop-in: OpenClaw handles the agent loop, while Memori adds recall, augmentation, sanitization, and observability around it.
How It Works
The plugin hooks into two points in OpenClaw's event lifecycle:
1.
before_prompt_build
— Intelligent Recall
When a user sends a message, the plugin:
Intercepts the event and extracts the user's prompt
Sanitizes the prompt (strips metadata, timestamps, system messages)
Queries the Memori API for relevant memories
Prepends matching memories to the agent's system context
The agent then responds with full awareness of prior context.
2.
agent_end
— Advanced Augmentation
After the agent finishes responding, the plugin:
Extracts the last user and assistant messages
Sanitizes both (removes thinking blocks, metadata fences, timestamps)
Sends the cleaned exchange to the Memori API
Memori extracts durable facts, updates stale ones, and merges duplicates
This runs asynchronously and never blocks the agent's response.

---

## Quickstart | Memori – Agent-native memory infrastructure

**URL:** https://memorilabs.ai/docs/memori-cloud/openclaw/quickstart

Quickstart | Memori – Agent-native memory infrastructure
Copy
OpenClaw Quickstart
Get persistent memory running in your OpenClaw gateway in three steps.
Prerequisites
OpenClaw
v2026.3.2
or later
A Memori API key from
app.memorilabs.ai
An Entity ID to attribute memories to (e.g., a user ID or agent name)
1. Install and Enable
# Install the plugin from npm
openclaw plugins
install
@memorilabs/openclaw-memori
# Enable it in your workspace
openclaw plugins
enable
openclaw-memori
# Restart the gateway to load the plugin
openclaw gateway restart
Copy
2. Configure
You need two values: your Memori API key and an Entity ID.
Option A: Via CLI (Recommended)
openclaw config
set
plugins.entries.openclaw-memori.config.apiKey
"YOUR_MEMORI_API_KEY"
openclaw config
set
plugins.entries.openclaw-memori.config.entityId
"your-app-user-id"
Copy
Option B: Via
openclaw.json
Add the following to
~/.openclaw/openclaw.json
:
{
"plugins"
:
{
"entries"
:
{
"openclaw-memori"
:
{
"enabled"
:
true
,
"config"
:
{
"apiKey"
:
"your-memori-api-key"
,
"entityId"
:
"your-app-user-id"
}
}
}
}
}
Copy
Configuration Options
Name
apiKey
Type
string
Required
Required
Description
Your Memori API key from
app.memorilabs.ai
.
Name
entityId
Type
string
Required
Required
Description
The unique identifier for the entity (user, agent, or tenant) to attribute memories to.
3. Verify
After configuring, restart the gateway and check the logs:
openclaw gateway restart
openclaw gateway logs
--filter
"[Memori]"
Copy
You should see:
[Memori] === INITIALIZING PLUGIN ===
[Memori] Tracking Entity ID: your-app-user-id
Copy
Test the Memory Loop
Send a message with a preference:
"I always use TypeScript and prefer functional patterns."
Check the logs for a successful augmentation:
[Memori] === AUGMENTATION HOOK START ===
[Memori] Capturing conversation turn...
[Memori] Augmentation successful!
Copy
In a new session, ask a question that should trigger recall:
"Write a hello world script."
The agent should recall and apply your TypeScript preference automatically:
[Memori] === RECALL HOOK START ===
[Memori] Executing SDK Recall...
[Memori] Successfully injected memory context.
Copy
What Happens Under the Hood
Once installed, the plugin works automatically on every conversation turn:
Phase
Hook
What the plugin does
Before response
before_prompt_build
Queries Memori for relevant memories and injects them into the agent's context
After response
agent_end
Extracts the user/assistant exchange, sanitizes it, and sends it to Memori for fact extraction
No changes to your agent's code or prompts are required. The plugin handles everything through OpenClaw's event lifecycle.

---

## Overview | Memori – Agent-native memory infrastructure

**URL:** https://memorilabs.ai/docs/memori-cloud/dashboard/overview

Overview | Memori – Agent-native memory infrastructure
Copy
Dashboard Overview
The Memori Cloud dashboard at
app.memorilabs.ai
is where you manage API keys, test memory in real-time, and monitor usage.
Dashboard Sections
API Keys
Create and manage your Memori API keys. The free plan unlocks 5,000 memories created and 15,000 recalled per
month.
Manage API Keys
.
Playground
Chat with an AI and watch memories get extracted in real-time. The fastest way
to understand how Memori works.
Try the Playground
.
Memory Usage
Plan
Memories Created / month
Memories Recalled / month
Requirements
Free (with API key)
5,000
15,000
Sign up and create an API key
Starter
25,000
100,000
Sign up and subscribe
Pro
150,000
500,000
Sign up and subscribe
Enterprise
Custom
Custom
Contact us
Getting Started
Sign up
— Go to
app.memorilabs.ai
and create an account
Create an API key
— Navigate to API Keys and generate your first key
Try the Playground
— Chat with an AI and see memories being extracted live
Integrate
— Copy your API key into your application code
import
os
from
memori
import
Memori
from
openai
import
OpenAI
client
=
OpenAI
(
)
mem
=
Memori
(
)
.
llm
.
register
(
client
)
mem
.
attribution
(
entity_id
=
"user_123"
,
process_id
=
"my-agent"
)
Copy
