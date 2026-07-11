# Kasa Smart — Real-Time Recycling Platform (Case Study)

> Architecture write-up of a cloud-native platform I built as a freelance engineer, digitizing bottle-recycling machines with real-time sessions and zero-discrepancy financial transactions.
>
> This is a documentation-only case study. The production codebase belongs to the client; the diagrams and decisions below describe a system I designed and implemented independently.

## What it is

A cloud-native ecosystem digitizing bottle recycling: physical kiosk machines, a user-facing mobile app, and a Node.js backend replacing paper vouchers with secure digital credit — end to end in under 1.5 seconds.

## Architecture

![Architecture diagram showing the User App and Machine App connecting via REST and Socket.io to a Node.js backend, which uses Firebase Auth, Firestore, and Realtime Database](./architecture.svg)

## Key engineering decisions

**Real-time session engine.** A bidirectional Socket.io channel carries the entire in-session flow — handshake, bottle scan, insert confirmation, balance updates — fanning out to both the user and machine socket simultaneously. An in-memory socket registry (`userId -> socketId`, `machineId -> socketId`) keeps event targeting O(1).

**Disconnection resilience.** A reconnect grace period lets a session resume seamlessly if either side drops mid-flow, bounded by a hard session timeout so nothing hangs open indefinitely.

**Polyglot persistence, chosen deliberately.** Firestore holds persistent, queryable data (users, wallets, transaction ledger, session history); Realtime Database holds ephemeral high-frequency state (active sessions, live machine status) because sub-second propagation matters more than query power there. The live map screen subscribes to RTDB directly from the client, skipping the backend entirely to reduce server load.

**Zero financial discrepancy.** Every wallet mutation runs inside a Firestore transaction (atomic read-modify-write), with balances stored in integer cents to eliminate both race conditions under concurrent load and floating-point rounding errors. A full append-only ledger backs every transaction.

**Auth pipeline.** Firebase Auth JWTs verified server-side; an Axios interceptor attaches a fresh token per request and force-refreshes on 401/403 with a single retry.

**Cloud-native deployment.** Dockerized, deployed on Google Cloud Run with Cloud Build — a stateless REST layer that scales horizontally.

## Design tradeoffs

- **Stateless REST vs. in-process socket state.** The REST layer scales horizontally on Cloud Run for free; Socket.io state lives in-process, so scaling beyond one instance would need sticky sessions or a Redis adapter. A conscious tradeoff for the current scale.
- **Two databases instead of one.** Firestore and RTDB were split by access pattern, not by default — cost and latency per operation differ enough at high update frequency to justify the added complexity.
- **A deliberately "dumb" kiosk.** The machine app never calls REST mid-session; all state is pushed over the socket, keeping the server authoritative and the machine simple.

## Honest limitations

- CORS is open in the prototype and would need to be restricted for a hardened production deployment.
- Socket.io currently runs single-process; a Redis adapter would be the next step for multi-instance scaling.

## Stack

Node.js · Express · Socket.io · Firebase (Auth, Firestore, Realtime Database) · React Native (Expo) · TanStack Query · Docker · Google Cloud Run
