# Kafka Learning Simulator

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)
![Single File](https://img.shields.io/badge/Single%20File-Yes-7c3aed?style=for-the-badge)
![No Dependencies](https://img.shields.io/badge/Dependencies-None-blue?style=for-the-badge)

An interactive, visual simulator for learning **Apache Kafka** core concepts — right in your browser. No install, no setup.

## Features

- **Producers & Messages** — Send messages with optional partition keys (hashed to a partition) or round-robin distribution
- **Topics & Partitions** — 3-partition topic with visual message queues and offset tracking
- **Consumer Groups** — Multiple consumers within a group (each partition read by exactly one consumer)
- **Multiple Groups** — Enable a second consumer group to see how groups independently read the same messages
- **Consumer Lag** — Slow down a consumer and watch lag build up in real time
- **Partition Rebalancing** — Add/remove consumers to see partitions reassign
- **Step-by-Step Tutorial** — Guided intro wizard and interactive tour
- **Learning Quests** — Built-in goals to reinforce understanding
- **Real-Life Analogies** — Kafka concepts mapped to a newspaper publishing analogy
- **Keyboard Shortcuts** — Space (Pause), R (Reset), S (Step), D (Demo)
- **Export/Import** — Save and load simulator state as JSON

## Usage

Open `kafka-simulator.html` in any modern browser.

Start with the intro wizard, then use the **Config** sidebar to send messages, adjust consumers, and enable the second group.

## Concepts Covered

| Concept | Description |
|---------|-------------|
| Topic | A named category/stream of messages |
| Partition | An ordered, immutable log within a topic |
| Offset | A sequential ID for each message in a partition |
| Producer | Publishes messages to a topic |
| Consumer | Reads messages from a topic |
| Consumer Group | A set of consumers that split partitions among themselves |
| Partition Key | A value that deterministically routes messages to the same partition |
| Round-Robin | Messages cycle across partitions when no key is provided |
| Consumer Lag | The difference between produced and consumed messages |
| Rebalancing | Partition reassignment when consumers join or leave a group |

## License

MIT
