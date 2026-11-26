# EX-02-Cross-Platform-Prompting-Evaluating-Diverse-Techniques-in-AI-Powered-Text-Summarization

## AIM
To evaluate and compare the effectiveness of prompting techniques (zero-shot, few-shot, chain-of-thought, role-based) across different AI platforms (e.g., ChatGPT, Gemini, Claude, Copilot) in a specific task: text summarization.

## Scenario:
You are part of a content curation team for an educational platform that delivers quick summaries of research papers to undergraduate students. Your task is to summarize a 500-word technical article on "The Basics of Blockchain Technology" using multiple AI platforms and prompting strategies.

Your goal is to determine which combination of prompting technique + platform provides the best summary in terms of:

Accuracy

Coherence

Simplicity

Speed

User experience

Here is the complete GitHub-ready assignment for **EX-02**, following your faculty's instructions. The prompts are progressively upgraded from Basic Prompt to Output Format Prompt using the same application: Text Summarization.

## ALGORITHM

1. Select a technical topic for text summarization: "The Basics of Blockchain Technology".
2. Prepare a technical passage explaining blockchain technology.
3. Enter a Basic Prompt into an AI platform to generate a simple summary.
4. Upgrade the prompt by assigning a specific role to the AI.
5. Add Context to explain the target audience and purpose.
6. Apply Constraints to control the length and complexity of the summary.
7. Specify an Output Format to organize the final response.
8. Compare the generated summaries based on accuracy, coherence, simplicity, and usefulness.
9. Identify the most effective prompt structure.

## 1. Basic Prompt

Prompt:

```
Summarize the following topic: The Basics of Blockchain Technology.
```

Output:

Blockchain is a digital technology that stores information in a secure and distributed manner. It consists of blocks connected together to form a chain. Each block contains transaction data, a timestamp, and a unique cryptographic hash. Blockchain operates through a decentralized network, making it difficult to modify stored information. It is widely used in cryptocurrencies, smart contracts, supply chain management, and digital transactions.

## 2. Role Prompt

Prompt:
```
Act as a computer science teacher. Explain and summarize the topic "The Basics of Blockchain Technology" in simple language so that undergraduate students can easily understand it.
```

Output:

Blockchain is a decentralized digital ledger used to store and manage information securely. It contains multiple blocks connected in chronological order. Each block stores transaction details and a unique hash that links it to the previous block. Instead of depending on a central authority, blockchain uses a network of computers to verify transactions. This technology provides transparency, security, and reliability. It is commonly used in cryptocurrency, banking, healthcare, and supply chain management.

## 3. Context Prompt

Prompt:
```
I am preparing educational content for undergraduate computer science students. They have basic computer knowledge but are new to blockchain technology. Summarize "The Basics of Blockchain Technology" to help them understand its meaning, working process, important features, and applications.
```

Output:

Blockchain is a digital record-keeping technology that stores information across multiple computers in a network. Information is grouped into blocks, and each block is connected using cryptographic hashes.

When a transaction occurs, the network verifies it through a consensus mechanism before adding it to the blockchain. Once recorded, changing the information becomes extremely difficult.

The main features of blockchain include decentralization, transparency, security, and immutability. Its applications include cryptocurrencies, smart contracts, digital identity, healthcare records, and supply chain management.

## 4. Constraint Prompt

Prompt:
```
Summarize "The Basics of Blockchain Technology" for undergraduate students.

Follow these constraints:

- Use simple and easy English.
- Keep the summary between 100 and 120 words.
- Avoid unnecessary technical terminology.
- Include the meaning, working process, main features, and applications.
- Do not include unrelated information.
```

Output:

Blockchain is a digital technology used to store information securely across multiple computers. It works by grouping data into blocks connected through cryptographic links. Each new block is verified by network participants before being added to the chain. This makes stored information difficult to change. Blockchain does not depend on a single central authority, making it decentralized. Its important features include security, transparency, reliability, and immutability. It is mainly used in cryptocurrencies, smart contracts, banking, healthcare, and supply chain management. Blockchain helps organizations maintain trustworthy digital records and conduct transactions securely without depending entirely on traditional centralized systems.

## 5. Output Format Prompt

Prompt:
```
Act as an educational content writer. Summarize "The Basics of Blockchain Technology" for undergraduate students.

Follow these requirements:

- Use simple English.
- Keep the summary between 100 and 120 words.
- Include all important concepts.
- Avoid unnecessary technical details.

Present the answer in the following format:

1. Introduction
2. How Blockchain Works
3. Key Features
4. Applications
5. Conclusion
```

Output:

### 1. Introduction

Blockchain is a digital technology that stores information securely across a network of computers.

### 2. How Blockchain Works

Information is stored in blocks connected using cryptographic hashes. Network participants verify transactions before adding new blocks.

### 3. Key Features

- Decentralization
- Security
- Transparency
- Immutability

### 4. Applications

- Cryptocurrency
- Smart contracts
- Banking
- Healthcare
- Supply chain management

### 5. Conclusion

Blockchain provides a secure and transparent method of storing and sharing digital information without depending on a single central authority.

## COMPARISON OF PROMPTING TECHNIQUES

| Prompt Type          | Main Purpose                    | Expected Improvement        |
| -------------------- | ------------------------------- | --------------------------- |
| Basic Prompt         | Gives a simple instruction      | Basic summary               |
| Role Prompt          | Assigns a specific role         | Better explanation          |
| Context Prompt       | Provides background information | More relevant content       |
| Constraint Prompt    | Defines limitations             | Concise and focused summary |
| Output Format Prompt | Specifies response structure    | Organized presentation      |

## RESULT

Thus, different prompt structures were successfully designed and tested for the application of text summarization using the topic "The Basics of Blockchain Technology".
