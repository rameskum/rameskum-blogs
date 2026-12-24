---
title: 'Apache Kafka Crash Course'
description: "A crash course on Apache Kafka: brokers, producers, consumers, topics and partitions, queue vs pub/sub, running a single-node KRaft broker locally, pros and cons, and common interview questions."
date: 2024-04-27T09:50:09-04:00
lastmod: 2026-12-23
draft: false
tags:
  - kafka
categories: notes
keywords:
  - apache
  - kafka
---

## Kafka - Distributed Stream Processing System

Kafka is an open-source distributed streaming platform. In simpler terms, it's a system that excels at handling large amounts of data that is constantly being generated. This data, often called streaming data, comes from various sources and needs to be processed quickly and efficiently.

- Push Poll Model

### Kafka Components

#### Kafka Broker

Default port `9092`

- **Producer**: Producer produces content
- **Consumer**: Consumer consumes the content

The producer/Consumer creates a TCP connection to the broker, which is bi-directional. That means both producer and broker can send and receive data from each other.

- **Topics**: Logical partitions where the consumer writes content to. It is mandatory for the consumer to specify the topic name for the content to be written, where as consumer need to specify from which topic to read from.

![borker](kafka-broker.png)

- Every message is assigned a position, and it is fast addressable.
- The consumer is pooling for more messages, unlike rabbit-mq.

**What to do if the topic grows large?**

- Sharding in case of the databases if the table grows large.
- Kafka borrows the same concept, called **partitions**.
- The producer now needs to figure out not only which topic to publish data to but also which partition to publish to.

##### Queue vs. PubSub

- Queue: Message published once, consumed once.
- PubSub: Message published once, consumed many times.

**Kafka asked: How can we do both?**
Answer: Consumer Group

#### Consumer Group

Invented to do parallel processing on partitions. Consumer groups remove the awareness of partitions from the consumer.

- To act like a queue, put all your consumers in one group.
- To act like a pub/sub, put each consumer in a unique group.
- We get parallel processing for free.

#### Distributed System

Spin up another broker, Kafka then marks Leader and follower.

It is possible that one broker be leader for one partition and a follower for another partition.

![kafkads](kafka-ds.png)

**But where is the leader information store?**

Meet **KRaft**: a group of controllers inside Kafka itself stores this information. Kafka 3.x and earlier used **ZooKeeper** for it, and Kafka 4 removed ZooKeeper.

### Example

#### Spin up Kafka cluster

```bash
# single-node Kafka in KRaft mode, no ZooKeeper needed - change the hostname
docker run --name kafka -p 9092:9092 -d \
  -e KAFKA_NODE_ID=1 \
  -e KAFKA_PROCESS_ROLES=broker,controller \
  -e KAFKA_LISTENERS=PLAINTEXT://:9092,CONTROLLER://:9093 \
  -e KAFKA_ADVERTISED_LISTENERS=PLAINTEXT://MacBook-Air.local:9092 \
  -e KAFKA_CONTROLLER_LISTENER_NAMES=CONTROLLER \
  -e KAFKA_LISTENER_SECURITY_PROTOCOL_MAP=CONTROLLER:PLAINTEXT,PLAINTEXT:PLAINTEXT \
  -e KAFKA_CONTROLLER_QUORUM_VOTERS=1@localhost:9093 \
  -e KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR=1 \
  apache/kafka:4.4.0
```

#### Write node js Producer/

**Creating a Topic**

```javascript
const { Kafka } = require('kafkajs');

async function run() {
	try {
		const kafka = new Kafka({
			clientId: 'myapp',
			brokers: ['MacBook-Air.local:9092'],
		});

		const admin = kafka.admin();
		console.log('connecting...');
		await admin.connect();
		console.log('connected.');
		// A-M, N-Z
		await admin.createTopics({
			topics: [
				{
					topic: 'users',
					numPartitions: 2,
				},
			],
		});
		console.log('topic created successfully');
		await admin.disconnect();
	} catch (ex) {
		console.error(`something went wrong ${ex}`);
	} finally {
		process.exit(0);
	}
}

run();
```

**Creating a Producer**

```javascript
const { Kafka } = require('kafkajs');

const msg = process.argv[2];

async function run() {
	try {
		const kafka = new Kafka({
			clientId: 'myapp',
			brokers: ['MacBook-Air.local:9092'],
		});

		const producer = kafka.producer();
		console.log('connecting...');
		await producer.connect();
		console.log('connected.');
		// A-M 0, N-Z 1
		const partition = msg[0] < 'N' ? 0 : 1;
		const result = await producer.send({
			topic: 'users',
			messages: [
				{
					value: msg,
					partition: partition,
				},
			],
		});
		console.log(`send successfully: ${JSON.stringify(result)}`);
		await producer.disconnect();
	} catch (ex) {
		console.error(`something went wrong ${ex}`);
	} finally {
		process.exit(0);
	}
}

run();
```

**Creating a Consumer**

```javascript
const { Kafka } = require('kafkajs');

async function run() {
	try {
		const kafka = new Kafka({
			clientId: 'myapp',
			brokers: ['MacBook-Air.local:9092'],
		});

		const consumer = kafka.consumer({
			groupId: 'group-1',
		});
		console.log('connecting...');
		await consumer.connect();
		console.log('connected.');
		await consumer.subscribe({
			topic: 'users',
			fromBeginning: true,
		});

		await consumer.run({
			eachMessage: async (result) => {
				console.log(
					`Received message ${result.message.value} on partition ${result.partition}`
				);
			},
		});
	} catch (ex) {
		console.error(`something went wrong ${ex}`);
	} finally {
	}
}

run();
```

### Pros & Cons of Kafka

#### Pros

- Append only Commit log
- Performance: Reading and Writing is fast.
- Distributed
- Long Polling
- Event driver, Pub sub, and Queue
- Scaling
- Parallel Processing

#### Cons

- ZooKeeper, a separate system to run (Kafka 3.x and earlier)
- Producer-explicit partition can lead to problems
- It is complex to install, configure, and manage

### Questions

### The messages in a partition in Kafka consumed sequentially by multiple consumers?

**Key Concepts:**

1. Topic: A category or feed name to which messages are published.
2. Partition: A partition is a division of a topic’s log. Each partition is an ordered, immutable sequence of messages.
3. Consumer Group: A group of consumers that work together to consume a topic. Each consumer in the group is assigned to one or more partitions exclusively.

**How Consumption Works:**

- Each partition is assigned to only one consumer within a consumer group.
- The consumer reads messages from the assigned partition sequentially. This means that messages are consumed in the order they were produced.
- Multiple consumers can be part of the same consumer group, and Kafka will distribute the partitions among them. However, within a single partition, the order of messages is maintained and consumed by only one consumer at a time.

**Example:**

Consider a topic with 3 partitions `(P0, P1, P2)` and a consumer group with 3 consumers `(C1, C2, C3)`:

- P0 might be assigned to C1.
- P1 might be assigned to C2.
- P2 might be assigned to C3.

Each consumer will consume messages from their respective partitions sequentially. If you **add more consumers than partitions**, some consumers **will be idle** as partitions cannot be split further.
