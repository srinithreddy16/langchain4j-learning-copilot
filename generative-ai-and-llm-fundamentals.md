# Generative AI and LLM fundamentals

Study notes for Java developers starting an LLM project.

An LLM turns your text into numbers, works out how the words relate, and predicts the answer one token at a time. Everything below explains a part of that sentence.

- AI is the big field. Machine learning, deep learning, and generative AI sit inside it.
- Neural networks learn patterns from examples instead of following hand-written rules.
- Tokens are the small pieces of text an LLM reads. They also set its limits and its cost.
- Embeddings are lists of numbers that capture what a token means.
- Transformers use attention to work out which words matter to each other.
- Hallucinations happen because the model predicts likely text and does not check facts.

## 1. About the series

These notes cover the AI theory that comes before the coding work. The learning path is:

1. AI theory (these notes)
2. Calling an LLM with basic Java code
3. OpenAI’s Java SDK
4. LangChain4j: chat memory, streaming, tool calling, and MCP
5. Agents, and several agents working together

You need Java first. The later coding sections use Java and Spring Boot to build AI applications.

## 2. AI, machine learning, deep learning, and generative AI

Traditional software does only what a developer coded. AI software learns from data, so it can handle inputs nobody wrote a rule for.

### Rules vs learning

Cats come in many sizes, colours, and breeds, so writing a rule for each is close to impossible. Showing the machine many examples works better. A child learns to spot a cat the same way.

```mermaid
flowchart LR
    subgraph rules [Rule-based software]
        R1[Developer writes rules] --> R2[Program follows those rules]
        R2 --> R3[Only known cases work]
    end

    subgraph learning [Learning software]
        L1[Show many examples] --> L2[Model finds patterns]
        L2 --> L3[New inputs can still work]
    end
```

### The AI family

Each field sits inside the one around it. Deep learning was developed when basic machine learning hit its limits on large sets of images, video, voice, and language.

```mermaid
flowchart TB
    AI[Artificial intelligence]
    ML[Machine learning]
    DL[Deep learning]
    GEN[Generative AI]
    LLM[Large language models]

    AI --> ML
    ML --> DL
    DL --> GEN
    GEN --> LLM
```

| Field | What it does |
| --- | --- |
| Artificial intelligence | Software that performs tasks that normally need human judgment |
| Machine learning | Learns patterns from data instead of using only hand-written rules |
| Deep learning | Machine learning that uses neural networks |
| Generative AI | Deep learning that creates new content such as text, images, or code |
| Large language model | A generative model specialised in human language |

## 3. Neural networks

A neural network is a system of connected artificial neurons, called nodes, that learns patterns from data. It borrows ideas from the human brain and works as a mathematical model of its own.

### House price example

```mermaid
flowchart LR
    A[Location] --> H1[Hidden node]
    B[Age of house] --> H1
    C[Size] --> H1
    A --> H2[Hidden node]
    B --> H2
    C --> H2
    H1 --> O[Predicted price]
    H2 --> O
```

- **Weight:** how much influence an input has. Location may matter more than the age of the house. The network learns weights during training; nobody types them in.
- **Activation function:** a filter that decides which information is important enough to pass on.
- **Training:** after seeing thousands of house records, the network adjusts its weights and predicts better.

```mermaid
flowchart LR
    D[Training examples] --> T[Compare prediction with real answer]
    T --> U[Adjust weights]
    U --> P[Better prediction]
    P --> T
```

## 4. Natural language processing (NLP)

NLP is the field of AI that teaches machines to work with human language. It is the bridge between people and computers.

- **Natural language:** what people speak, such as Hindi, Kannada, Tamil, Telugu, Spanish, or French. Java and Python are programming languages.
- **Processing:** understanding the language coming in and generating the language going out.

Tell a friend “I’m running late” and they know you are not jogging. Computers work with numbers, so they need NLP to get that meaning. You see it in email suggestions, Siri, and translation tools.

### Evolution of NLP

LLMs did not appear overnight. They are the latest step in a long line of improvements.

```mermaid
flowchart LR
    S1[1. Rule-based NLP] --> S2[2. Statistical NLP]
    S2 --> S3[3. Machine learning NLP]
    S3 --> S4[4. Neural networks and embeddings]
    S4 --> S5[5. Transformers and LLMs]
```

| Stage | Idea |
| --- | --- |
| Rule-based NLP | People write grammar and dictionary rules |
| Statistical NLP | The system counts patterns in large text collections |
| Machine learning NLP | Models learn from labelled examples |
| Neural networks and embeddings | Words become vectors that capture meaning |
| Transformers and LLMs | Attention models read context and generate language |

## 5. What a large language model (LLM) is

An LLM is an AI program trained on a huge amount of text so it can understand and generate human language.

| Word | What it means |
| --- | --- |
| Large | Trained on enormous text (books, articles, documentation, websites) and built with billions of parameters or more |
| Language | Its speciality: reading, writing, summarising, translating, coding, and conversation |
| Model | The trained program that performs the task |

Parameters are the values the model learned during training. They include the weights from section 3. More parameters and more data usually make a better model, but not always.

Examples are GPT (OpenAI, used in ChatGPT), Gemini (Google), and Claude (Anthropic). One model can do many jobs, so you do not need a separate app for each.

## 6. Tokens and the context window

LLMs read tokens, not words. A token is a small piece of text, and tokenization is the step that splits a sentence into tokens.

For example, “I love learning AI” may become four tokens: `I` `love` `learning` `AI`.

- A token can be a whole word, part of a word, a punctuation mark, or a special character.
- The split depends on the tokenizer the model uses.
- API cost is based on tokens, for both what you send and what the model writes back.

```mermaid
flowchart LR
    T["I love learning AI"] --> K[Tokenizer]
    K --> A[I]
    K --> B[love]
    K --> C[learning]
    K --> D[AI]
```

The **context window** is the maximum number of tokens a model can consider at once. 128K means about 128,000 tokens, not words.

```mermaid
flowchart TB
    W[Context window]
    E[Early instruction tokens]
    M[Middle conversation tokens]
    L[Latest user message]
    X[Tokens that no longer fit]

    E -.-> X
    M --> W
    L --> W
```

This is why a chatbot can seem to forget your early instructions. Those tokens no longer fit. A document bigger than the window has the same problem. RAG, covered later in the series, helps by giving the model only the relevant parts.

## 7. Embeddings, vectors, and dimensions

Computers understand numbers, not words, so each token is turned into a list of numbers that captures its meaning.

```mermaid
flowchart LR
    A[Text] --> B[Tokens]
    B --> C[Token IDs]
    C --> D[Embeddings]
    D --> E[Vectors with many dimensions]
```

- **Token ID:** a unique number for a token. It says nothing about meaning.
- **Embedding:** the numerical representation that does capture meaning. Words, sentences, or whole documents can have one.
- **Vector:** the list of numbers an embedding is stored as.
- **Dimensions:** how many numbers are in the vector. Four numbers means four dimensions. Real models use hundreds or thousands. 1,536 is a common size, and many popular models use fewer, such as 384 or 768. More dimensions can hold more detail.

```mermaid
flowchart TB
    subgraph space [Embedding space, simplified to two dimensions]
        CAT[cat]
        DOG[dog]
        KITTEN[kitten]
        JAVA[Java language]
        CODE[programming]
        ISLAND[Java island]
    end

    CAT --- DOG
    CAT --- KITTEN
    JAVA --- CODE
    ISLAND --- JAVA
```

Words with similar meaning sit closer together. The distance between vectors powers semantic search, which finds results by meaning instead of exact words.

## 8. Transformers and attention

A transformer is the neural network design behind most modern LLMs. Google researchers introduced it in the 2017 paper “Attention Is All You Need”.

Older designs such as RNNs and LSTMs struggled to keep context in long sentences. Transformers handle this much better.

### Stacked layers

Modern models stack dozens of layers, sometimes more. Each layer improves the understanding a little. The number of layers is fixed. What repeats is the full pass, once for each new token.

```mermaid
flowchart TB
    IN[Token embeddings] --> L1[Layer 1: attention + feed-forward]
    L1 --> L2[Layer 2: attention + feed-forward]
    L2 --> L3[Layer 3: attention + feed-forward]
    L3 --> MORE[More layers]
    MORE --> OUT[Next-token scores]
```

### Attention

Attention helps the model focus on the words that matter most to each other.

```mermaid
flowchart LR
    THE[The] --> IT
    ANIMAL[animal] --> IT
    DID[didn't] --> IT
    CROSS[cross] --> IT
    STREET[street] --> IT
    BECAUSE[because] --> IT
    IT[it] --> ANIMAL
    WAS[was] --> IT
    TIRED[tired]
```

In “The animal didn’t cross the street because it was tired”, attention links **it** to **animal**.

It also settles double meanings. In “Java is a programming language” and “I visited Java last year”, the words nearby show whether Java is the language or the island.

### Encoder and decoder

- **Encoder:** reads the input and understands it.
- **Decoder:** generates the output, one token at a time.

The original transformer had both. GPT models, which power ChatGPT, use only the decoder.

```mermaid
flowchart LR
    subgraph original [Original transformer]
        ENC[Encoder: understand input] --> DEC[Decoder: generate output]
    end

    subgraph gpt [GPT-style model]
        DEC2[Decoder only: generate one token at a time]
    end
```

## 9. How an LLM answers, end to end

This flow joins tokens, embeddings, and transformers into one path from prompt to response.

```mermaid
flowchart TB
    P[1. Prompt text] --> T[2. Split into tokens]
    T --> I[3. Convert tokens to IDs]
    I --> E[4. Turn IDs into embeddings]
    E --> X[5. Transformer layers use attention]
    X --> N[6. Predict the next token]
    N --> A[7. Append that token to the answer]
    A -->|repeat until the answer is complete| X
```

The loop is why chat answers appear on screen bit by bit.

## 10. Open models and closed models

You rent a closed model through an API. You download an open-weight model and run it yourself. AI engineers use both.

```mermaid
flowchart LR
    subgraph closed [Closed model]
        APP1[Your Java app] --> API[Provider API]
        API --> HOST[Provider servers]
    end

    subgraph open [Open-weight model]
        APP2[Your Java app] --> LOCAL[Your machine or servers]
        LOCAL --> MODEL[Downloaded model, for example with Ollama]
    end
```

A closed model is like Netflix: you subscribe and watch, and the company keeps control.

| | Closed | Open-weight |
| --- | --- | --- |
| Examples | GPT, Claude, Gemini | Llama, Mistral, Gemma |
| How you use it | API key and API call | Download it, for example with Ollama |
| Main cost | Tokens | Your own GPUs and servers |
| Control | The provider decides | You decide, and you can fine-tune |
| Best for | Building fast with nothing to host | Sensitive data, heavy use, deep customisation |

Open-weight is not the same as open source. You get the trained model, and usually not the training data or training code. Free to download does not mean free of rules, so read the licence before commercial use.

Self-hosting keeps data in your network. It is secure when you also secure your own servers.

## 11. Hallucinations

A hallucination is an answer that sounds confident and is wrong or made up. Examples are naming the winner of the 2038 FIFA World Cup, or inventing a Java method that does not exist.

It happens because an LLM predicts the next likely token. It does not verify facts. Missing information and vague questions make it worse.

You can reduce hallucinations, and they can still happen:

| Method | How it helps |
| --- | --- |
| Clear prompts | Leave less room for guessing |
| System prompts | Set how the model should behave |
| Give context | Puts the facts in front of the model |
| RAG | Finds relevant documents and adds them to the prompt |
| Tool calling and MCP | Fetch live data from outside the model |
| Fact-checking | Catches errors before you rely on the answer |

```mermaid
flowchart LR
    Q[Vague question or missing facts] --> M[Model predicts likely tokens]
    M --> H[Confident but wrong answer]
    C[Clear prompt, context, RAG, tools, fact-check] --> R[Lower chance of hallucination]
```

## Corrections kept with these notes

- **Transformer year:** 2017 is correct.
- **Embedding size:** 1,536 is common, and many popular models use fewer dimensions, such as 384 or 768.
- **Repeating layers:** the number of layers is fixed. The full pass repeats once for each new token.
- **Security:** self-hosting keeps data in your network when your own servers are secured.

## Test yourself

**Why is deep learning a part of machine learning?**  
It also learns from data, and it uses neural networks to do it.

**What is the difference between a token ID and an embedding?**  
A token ID is only a label. An embedding is a vector that captures meaning.

**Why might a chatbot forget your first instruction?**  
The conversation has grown past the context window, so those tokens are no longer read.

**What are the two main parts of a transformer layer?**  
Attention, then a feed-forward network.

**A bank wants its data to stay in-house. Which type of model fits?**  
An open-weight model running on its own servers.

**Why do LLMs hallucinate?**  
They predict likely tokens and do not check facts.
