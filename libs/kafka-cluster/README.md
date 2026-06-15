# Kafka Cluster Setup

This directory contains the configurations and documentation for a high-availability Kafka cluster setup.

## Failover Architecture

For Kafka to tolerate broker failures without service interruption, we run a 3-broker cluster.

```
                  +--------------------------------+
                  |           Zookeeper            |
                  +--------------------------------+
                    /             |              \
                   /              |               \
   +--------------------+ +--------------------+ +--------------------+
   |      kafka-1       | |      kafka-2       | |      kafka-3       |
   | (Leader Partition) | | (Follower / ISR)   | | (Follower / ISR)   |
   +--------------------+ +--------------------+ +--------------------+
             \                    |                    /
              \                   |                   /
            +-------------------------------------------+
            |               Client (App)                |
            |   Bootstrap: kafka-1, kafka-2, kafka-3    |
            +-------------------------------------------+
```

### High-Availability & Leader Election Properties

1. **Replication Factor (`replication.factor = 3`)**:
   Every topic created in this cluster will replicate its partitions across all 3 brokers. This means if any one broker goes down, the complete partition data exists on the other two brokers.

2. **Min In-Sync Replicas (`min.insync.replicas = 2`)**:
   This guarantees that writes will only succeed if at least 2 replica brokers (e.g., the leader and at least one follower) acknowledge the write. This prevents data loss and ensures that the followers are fully up-to-date and ready to take over as leader.

3. **Bootstrap Servers**:
   Our client apps are configured with a list of all three brokers:
   `KAFKA_BROKER=kafka-1:29092,kafka-2:29092,kafka-3:29092`
   Even if the primary bootstrap server (`kafka-1`) is offline, the client can bootstrap through `kafka-2` or `kafka-3`.

4. **Automatic Leader Takeover**:
   When the partition leader broker goes offline:
   - Zookeeper detects the broker node crash.
   - The Kafka controller elects one of the remaining in-sync replica (ISR) followers as the new leader.
   - The NestJS Kafka clients fetch the updated metadata cluster state and automatically route their requests to the new leader broker without any downtime or manual intervention.

---

## How to Run & Verify Failover

### 1. Spin up the entire system
Run docker-compose from the root of the workspace:
```bash
docker compose up -d
```

### 2. Verify all brokers are running
Ensure `eventflowapp-kafka-1`, `eventflowapp-kafka-2`, and `eventflowapp-kafka-3` are running:
```bash
docker compose ps
```
You can also visit Kafka UI at `http://localhost:8080` to see the cluster status.

### 3. Simulate Failover
To simulate the failure of a leader broker:
1. Identify the leader of a topic using Kafka UI.
2. Stop the leader broker container (e.g., if `kafka-1` is leader):
   ```bash
   docker compose stop kafka-1
   ```
3. Check the Kafka UI or log output. You will notice:
   - The remaining two brokers automatically negotiate and elect one of the followers as the new leader.
   - The NestJS microservices will log a reconnect attempt and resume publishing/consuming messages seamlessly.
